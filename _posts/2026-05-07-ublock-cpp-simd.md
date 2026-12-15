---
title: 《密码工程》大作业：分组密码软件实现——uBlock
description: 使用 C++17 与 SSSE3 指令集实现国产分组密码 uBlock-128/128
author: lamaper
date: 2026-05-07 13:29:00 +0800
categories: [Cryptography, System]
tags: [uBlock, block-cipher, C++, SIMD, SSSE3]
math: true
mermaid: false
toc: true
render_with_liquid: false
---

## 一、算法介绍

uBlock算法是吴文玲等人提出的一族国产分组密码算法，其分组长度和密钥长度分别支持128 bit和256 bit，根据不同分组长度和密钥长度共分为三种算法，记为uBlock-128/128、uBlock-128/256和uBlock-256/256。uBlock算法的整体设计实现了安全、效率和适应性的平衡，并且在差分分析、线性分析等多种密码分析下具有足够的安全冗余。同时算法适应各种软硬件平台，可以结合不同的软硬件条件进行高速、轻量化实现。

在uBlock算法公开代码中，其使用了位宽为128 bit的SSE指令集进行软件实现。同时公开论文提出若使用AVX2指令集，将有望进一步提升uBlock-256/256算法的加解密速度，展现其性能优势。由于uBlock分组密码算法是2019年新提出的算法，目前国内外尚未有公开发表的关于uBlock算法软件快速实现方法的研究成果。提高uBlock国产分组密码算法的软件实现性能，有利于推动我国密码算法产品的研发和应用、促进实现密码算法产品的自主可控。

与该算法相关的信息可以在中国密码学会“全国密码算法设计竞赛进入第二轮分组算法”页面中找到，该页面提供了详细的信息，包括算法设计文档、算法C++实现、测试信息等。

算法设计文档详细地介绍了算法的实现细节，我直接依照设计文档进行软件实现。本人能力有限，尽力实现了uBlock-128/128算法，即128位分组长度、128位密钥长度、16轮迭代次数。

## 二、具体实现

为了兼顾性能和开发手感，我选择使用C++进行开发。为了更加现代，同时便利构建和调试过程，我采用C++17标准，使用CMake构建，编译器选用MSVC。

程序核心部分实现了密钥扩展、单分组加密、单分组解密以及基于多分组数据的ECB、CBC两种工作模式。其中，算法核心按照官方参考实现中的轮常量、S 盒、逆S盒和轮函数结构进行还原，并将原始单文件代码整理为更清晰的工程化模块：

- `ublock.*` 负责分组密码核心运算；
- `modes.*` 负责工作模式与 PKCS#7 填充；
- `io.*` 负责文件读写、十六进制密钥解析以及保留图像文件头的图像加解密处理；
- `main.cpp` 提供命令行入口，支持自检、吞吐量测试、普通文件加解密、图像加解密和轮密钥导出等功能。

为了增强程序的可维护性、实用性，我在实现过程中还加入异常类和异常提示，便于课程作业展示和后续维护。此外，我参考了设计文档的实现，添加了SSSE3 (SIMD) 指令集来做并行化的 S盒查表和位运算优化。

### （一）基础定义

首先定义uBlock的基础加解密类，写入基本信息，定义基本行为写入`ublock.h`头文件：

```cpp
namespace ublock {

class UBlock128Cipher {
public:
    static constexpr size_t kBlockSize = 16;
    static constexpr size_t kRoundCount = 16;

    using Block = std::array<uint8_t, kBlockSize>;
    using RoundKeyBytes = std::array<uint8_t, 32>;
    using ExpandedKey = std::array<RoundKeyBytes, kRoundCount + 1>;
    using ExportedRoundKeys = std::array<Block, kRoundCount + 1>;

    UBlock128Cipher() = default;
    explicit UBlock128Cipher(const Block& key);

    void setKey(const Block& key);

    [[nodiscard]] const ExpandedKey& expandedKey() const;
    [[nodiscard]] ExportedRoundKeys exportRoundKeys(bool reverseOrder = false) const;

    void encryptBlock(const uint8_t* plain, uint8_t* cipher) const;
    void decryptBlock(const uint8_t* cipher, uint8_t* plain) const;

private:
    void requireInitialized() const;

    ExpandedKey roundKeys_{};
    bool initialized_ = false;
};

}  // namespace ublock
```

其中，`void setKey(const Block& key)` 的用途是密钥扩展，依照文档中的内容，逻辑是：先把主密钥放进寄存器，再逐轮更新寄存器，取左侧 n 比特作为轮密钥。

预期情况下，主密钥首先进入 `unpackBlock`，因为 uBlock 文档里的状态和密钥扩展都是按4比特半字节来描述的，而程序输入是普通16字节，所以代码先把每个字节拆成高4位和低4位，整理成两个16维状态。接着，代码把当前寄存器内容保存为第0组轮密钥，也就是文档里说的白化密钥。然后进入16轮循环，每轮都用轮常量异或、S盒替换、寄存器重排和状态更新来生成下一轮轮密钥，最后存进`roundKeys_`。

做如下实现：

```cpp
void UBlock128Cipher::setKey(const Block& key) {
    const __m128i sk = _mm_setr_epi8(0, 2, 4, 6, 8, 10, 12, 14, 3, 1, 7, 5, 11, 9, 15, 13);
    const __m128i c5 = _mm_setr_epi8(0, 1, 2, 3, 4, 5, 6, 7, kShuffleZero, kShuffleZero, kShuffleZero, kShuffleZero, kShuffleZero, kShuffleZero, kShuffleZero, kShuffleZero);
    const __m128i c6 = _mm_setr_epi8(kShuffleZero, kShuffleZero, kShuffleZero, kShuffleZero, kShuffleZero, kShuffleZero, kShuffleZero, kShuffleZero, 8, 9, 10, 11, 12, 13, 14, 15);
    const __m128i c7 = _mm_setr_epi8(8, 9, 10, 11, 12, 13, 14, 15, 0, 1, 2, 3, 4, 5, 6, 7);
    const __m128i c8 = _mm_setr_epi8(6, 0, 8, 13, 1, 15, 5, 10, 4, 9, 12, 2, 11, 3, 7, 14);

    __m128i state1{};
    __m128i state2{};

    // 第 0 轮保存白化密钥，之后再按文档中的递推规则生成 16 轮子密钥。
    unpackBlock(key.data(), state1, state2);
    storeRoundKey(roundKeys_, 0, state1, state2);

    for (size_t i = 1; i <= kRoundCount; ++i) {
        state1 = _mm_shuffle_epi8(state1, c8);

        __m128i roundConstant = _mm_loadu_si128(reinterpret_cast<const __m128i*>(kRoundConstants[i - 1]));
        roundConstant = _mm_xor_si128(roundConstant, state1);

        const __m128i t1 = _mm_shuffle_epi8(ublockSBox(), roundConstant);
        const __m128i t2 = _mm_shuffle_epi8(sk, roundConstant);
        const __m128i t3 = _mm_shuffle_epi8(t1, c5);
        const __m128i t4 = _mm_shuffle_epi8(t2, c6);

        __m128i nextState1 = _mm_xor_si128(t3, t4);
        nextState1 = _mm_xor_si128(nextState1, state2);

        const __m128i nextState2 = _mm_shuffle_epi8(state1, c7);
        state1 = nextState1;
        state2 = nextState2;

        storeRoundKey(roundKeys_, i, state1, state2);
    }

    initialized_ = true;
}
```

这里最重要的静态常量是`kRoundConstants`，它就是设计文档表6里的 $RC_i$，也就是每轮密钥扩展时用到的 32 比特常数，只不过代码里为了方便 `pshufb` 运算，把它写成了 16 个半字节：

```cpp
constexpr uint8_t kRoundConstants[16][16] = {
    {0x9, 0x8, 0x8, 0xc, 0xc, 0x9, 0xd, 0xd, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0},
    {0xf, 0x0, 0xe, 0x4, 0xa, 0x1, 0xb, 0x5, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0},
    {0x2, 0x1, 0x3, 0x5, 0x7, 0x0, 0x6, 0x4, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0},
    {0x8, 0x3, 0x9, 0x7, 0xd, 0x2, 0xc, 0x6, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0},
    {0xc, 0x7, 0xd, 0x3, 0x9, 0x6, 0x8, 0x2, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0},
    {0x4, 0xf, 0x5, 0xb, 0x1, 0xe, 0x0, 0xa, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0},
    {0x5, 0xe, 0x4, 0xa, 0x0, 0xf, 0x1, 0xb, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0},
    {0x7, 0xc, 0x6, 0x8, 0x2, 0xd, 0x3, 0x9, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0},
    {0x3, 0x9, 0x2, 0xd, 0x6, 0x8, 0x7, 0xc, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0},
    {0xb, 0x3, 0xa, 0x7, 0xe, 0x2, 0xf, 0x6, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0},
    {0xa, 0x7, 0xb, 0x3, 0xf, 0x6, 0xe, 0x2, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0},
    {0x8, 0xe, 0x9, 0xa, 0xd, 0xf, 0xc, 0xb, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0},
    {0xd, 0xc, 0xc, 0x8, 0x8, 0xd, 0x9, 0x9, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0},
    {0x7, 0x8, 0x6, 0xc, 0x2, 0x9, 0x3, 0xd, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0},
    {0x3, 0x0, 0x2, 0x4, 0x6, 0x1, 0x7, 0x5, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0},
    {0xa, 0x1, 0xb, 0x5, 0xf, 0x0, 0xe, 0x4, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0}
};
```

另一个关键常量是 `c8`，它在 `setKey` 内部定义，对应手册表 5 里的 `PK1`，专门用于 uBlock-128/128 的密钥状态置换。`sk`、`c5`、`c6`、`c7` 不是手册里直接列出的表，而是实现层辅助常量，用来把手册图 2 里的 `S(K1)`、`T(K1)`、左右半部拼接和寄存器移动，压缩成几条 shuffle 指令完成。

### （二）加密过程

```cpp
void UBlock128Cipher::encryptBlock(const uint8_t* plain, uint8_t* cipher) const {
    requireInitialized();

    const __m128i l1 = _mm_setr_epi8(2, 3, 6, 7, 8, 9, 12, 13, 0, 1, 4, 5, 14, 15, 10, 11);
    const __m128i l2 = _mm_setr_epi8(4, 5, 14, 15, 10, 11, 0, 1, 2, 3, 12, 13, 8, 9, 6, 7);
    const __m128i a1 = _mm_setr_epi8(1, 2, 3, 4, 5, 6, 7, 0, 9, 10, 11, 12, 13, 14, 15, 8);
    const __m128i a2 = _mm_setr_epi8(2, 3, 4, 5, 6, 7, 0, 1, 10, 11, 12, 13, 14, 15, 8, 9);
    const __m128i a3 = _mm_setr_epi8(5, 6, 7, 0, 1, 2, 3, 4, 13, 14, 15, 8, 9, 10, 11, 12);

    __m128i state1{};
    __m128i state2{};
    unpackBlock(plain, state1, state2);

    for (size_t i = 0; i < kRoundCount; ++i) {
        // 每一轮依次执行轮密钥加/S盒/线性扩散和字节置换
        const __m128i key1 = _mm_loadu_si128(reinterpret_cast<const __m128i*>(roundKeys_[i].data()));
        const __m128i key2 = _mm_loadu_si128(reinterpret_cast<const __m128i*>(roundKeys_[i].data() + 16));

        state1 = _mm_xor_si128(state1, key1);
        state2 = _mm_xor_si128(state2, key2);

        state1 = _mm_shuffle_epi8(ublockSBox(), state1);
        state2 = _mm_shuffle_epi8(ublockSBox(), state2);

        state2 = _mm_xor_si128(state2, state1);
        state1 = _mm_xor_si128(state1, _mm_shuffle_epi8(state2, a1));
        state2 = _mm_xor_si128(state2, _mm_shuffle_epi8(state1, a2));
        state1 = _mm_xor_si128(state1, _mm_shuffle_epi8(state2, a2));
        state2 = _mm_xor_si128(state2, _mm_shuffle_epi8(state1, a3));
        state1 = _mm_xor_si128(state1, state2);

        state1 = _mm_shuffle_epi8(state1, l1);
        state2 = _mm_shuffle_epi8(state2, l2);
    }

    const __m128i finalKey1 = _mm_loadu_si128(reinterpret_cast<const __m128i*>(roundKeys_[kRoundCount].data()));
    const __m128i finalKey2 = _mm_loadu_si128(reinterpret_cast<const __m128i*>(roundKeys_[kRoundCount].data() + 16));
    state1 = _mm_xor_si128(state1, finalKey1);
    state2 = _mm_xor_si128(state2, finalKey2);

    packBlock(state1, state2, cipher);
}
```

进入`encryptBlock`后，第一步还是先调用`unpackBlock`，因为手册里的 $X = X_0 \parallel X_1$ 是半字节状态，不是普通字节数组。然后开始 16 轮循环。每一轮先把当前状态和对应子密钥异或；接着做S盒层：

```cpp
inline __m128i ublockSBox() {
    return _mm_setr_epi8(0x7, 0x4, 0x9, 0xc, 0xb, 0xa, 0xd, 0x8, 0xf, 0xe, 0x1, 0x6, 0x0, 0x3, 0x2, 0x5);
}
```

![uBlock 轮函数结构](/assets/img/post/ublock/image1.png)

然后做线性扩散层；最后再做文档里的$PL$和$PR$。16轮结束后，再做一次最终白化密钥异或，然后调用`packBlock`把内部半字节状态拼回16字节密文。

其中，`l1` 和 `l2` 对应文档表2中 $128PL$ 和 $128PR$，负责每轮最后的字节/半字节置换；`a1`、`a2`、`a3` 是实现时为了把手册图1里的几次循环移位和异或扩散写成 `shuffle + xor` 而构造的置换掩码，本质上是在实现文档中 $\lll 4$、$\lll 8$、$\lll 20$ 这几种扩散公式；`c1` 到 `c4` 不是算法参数，只在`unpackBlock`和 `packBlock`用，用来做字节和半字节的转换。

### （三）解密过程

```cpp
void UBlock128Cipher::decryptBlock(const uint8_t* cipher, uint8_t* plain) const {
    requireInitialized();

    const __m128i l1 = _mm_setr_epi8(8, 9, 0, 1, 10, 11, 2, 3, 4, 5, 14, 15, 6, 7, 12, 13);
    const __m128i l2 = _mm_setr_epi8(6, 7, 8, 9, 0, 1, 14, 15, 12, 13, 4, 5, 10, 11, 2, 3);
    const __m128i a1 = _mm_setr_epi8(1, 2, 3, 4, 5, 6, 7, 0, 9, 10, 11, 12, 13, 14, 15, 8);
    const __m128i a2 = _mm_setr_epi8(2, 3, 4, 5, 6, 7, 0, 1, 10, 11, 12, 13, 14, 15, 8, 9);
    const __m128i a3 = _mm_setr_epi8(5, 6, 7, 0, 1, 2, 3, 4, 13, 14, 15, 8, 9, 10, 11, 12);

    __m128i state1{};
    __m128i state2{};
    unpackBlock(cipher, state1, state2);

    for (size_t i = kRoundCount; i > 0; --i) {
        // 解密按相反顺序执行各轮，并使用逆置换和逆S盒恢复明文状态
        const __m128i key1 = _mm_loadu_si128(reinterpret_cast<const __m128i*>(roundKeys_[i].data()));
        const __m128i key2 = _mm_loadu_si128(reinterpret_cast<const __m128i*>(roundKeys_[i].data() + 16));

        state1 = _mm_xor_si128(state1, key1);
        state2 = _mm_xor_si128(state2, key2);

        state1 = _mm_shuffle_epi8(state1, l1);
        state2 = _mm_shuffle_epi8(state2, l2);

        state1 = _mm_xor_si128(state1, state2);
        state2 = _mm_xor_si128(state2, _mm_shuffle_epi8(state1, a3));
        state1 = _mm_xor_si128(state1, _mm_shuffle_epi8(state2, a2));
        state2 = _mm_xor_si128(state2, _mm_shuffle_epi8(state1, a2));
        state1 = _mm_xor_si128(state1, _mm_shuffle_epi8(state2, a1));
        state2 = _mm_xor_si128(state2, state1);

        state1 = _mm_shuffle_epi8(ublockInverseSBox(), state1);
        state2 = _mm_shuffle_epi8(ublockInverseSBox(), state2);
    }

    const __m128i firstKey1 = _mm_loadu_si128(reinterpret_cast<const __m128i*>(roundKeys_[0].data()));
    const __m128i firstKey2 = _mm_loadu_si128(reinterpret_cast<const __m128i*>(roundKeys_[0].data() + 16));
    state1 = _mm_xor_si128(state1, firstKey1);
    state2 = _mm_xor_si128(state2, firstKey2);

    packBlock(state1, state2, plain);
}
```

解密过程整体流程与加密相反。先 `unpackBlock`，把密文拆成内部状态；然后从最后一轮密钥往前迭代。每轮先做轮密钥加，再做逆置换，再做逆扩散，再做逆S盒。所有轮做完后，再和第 0 组白化密钥异或，最后`packBlock` 输出明文。

其中，`ublockInverseSBox`直接来自文档表 3 的逆 S 盒：

```cpp
inline __m128i ublockInverseSBox() {
    return _mm_setr_epi8(0xc, 0xa, 0xe, 0xd, 0x1, 0xf, 0xb, 0x0, 0x7, 0x2, 0x5, 0x4, 0x3, 0x6, 0x9, 0x8);
}
```

`l1`、`l2` 则对应文档表 4 中 $128PL^{-1}$ 和 $128PR^{-1}$。

### （四）ECB实现与CBC实现

ECB的实现十分直接，即逐块调用 `encryptBlock`/`decryptBlock`。

```cpp
void encryptBlocksEcb(const UBlock128Cipher& cipher, const uint8_t* input, uint8_t* output, size_t blockCount) {
    for (size_t i = 0; i < blockCount; ++i) {
        cipher.encryptBlock(input + i * UBlock128Cipher::kBlockSize, output + i * UBlock128Cipher::kBlockSize);
    }
}

void decryptBlocksEcb(const UBlock128Cipher& cipher, const uint8_t* input, uint8_t* output, size_t blockCount) {
    for (size_t i = 0; i < blockCount; ++i) {
        cipher.decryptBlock(input + i * UBlock128Cipher::kBlockSize, output + i * UBlock128Cipher::kBlockSize);
    }
}
```

CBC的实现稍显复杂，首先会在加密前先把当前明文块和前一块密文或 IV 异或，在解密后再异或回来。

```cpp
void encryptBlocksCbc(
    const UBlock128Cipher& cipher,
    const uint8_t* input,
    uint8_t* output,
    size_t blockCount,
    const Block& iv) {
    Block previous = iv;
    Block mixed{};

    for (size_t i = 0; i < blockCount; ++i) {
        const uint8_t* plainBlock = input + i * UBlock128Cipher::kBlockSize;
        uint8_t* cipherBlock = output + i * UBlock128Cipher::kBlockSize;

        xorBlock(plainBlock, previous.data(), mixed.data());
        cipher.encryptBlock(mixed.data(), cipherBlock);
        std::copy(cipherBlock, cipherBlock + UBlock128Cipher::kBlockSize, previous.begin());
    }
}

void decryptBlocksCbc(
    const UBlock128Cipher& cipher,
    const uint8_t* input,
    uint8_t* output,
    size_t blockCount,
    const Block& iv) {
    Block previous = iv;
    Block decrypted{};

    for (size_t i = 0; i < blockCount; ++i) {
        const uint8_t* cipherBlock = input + i * UBlock128Cipher::kBlockSize;
        uint8_t* plainBlock = output + i * UBlock128Cipher::kBlockSize;

        cipher.decryptBlock(cipherBlock, decrypted.data());
        xorBlock(decrypted.data(), previous.data(), plainBlock);
        std::copy(cipherBlock, cipherBlock + UBlock128Cipher::kBlockSize, previous.begin());
    }
}
```

此外，CBC模式为了实现对图像加解密，做了部分优化：普通文件会经过 `encryptWithPadding`和`decryptWithPadding`做PKCS#7填充；图像模式则会先在 `resolveImageHeaderSize`判断文件头长度，再由`encryptImagePreservingHeader` 或 `decryptImagePreservingHeader`保留文件头，只处理像素数据区。

## 三、正确性验证与吞吐量评估

正确性验证采用了官方参考向量和自建回归测试两层方式。首先，程序使用官方 `uBlock_Windows_128_128.cpp` 中相同的测试密钥和明文，对单分组加密结果进行比对，得到密文 `32122bedd023c429023470e1158c147d`，与参考实现一致。然后，又对单分组加解密往返、17 组轮密钥导出、ECB 模式文件加解密往返、CBC 模式文件加解密往返，以及 ECB、CBC 两种模式下 BMP 图像保留文件头后的加解密往返分别进行了测试，全部通过，共 7 项自检成功，说明实现的密钥扩展、轮函数、模式封装与文件处理逻辑是正确的。

吞吐量评估在Visual Studio 2022、x64、Release配置下进行，测试方式为对8 MiB 缓冲区重复加密16次，总处理数据量为 128 MiB。实测结果表明，ECB 模式吞吐量约为 318.88 MiB/s，CBC 模式吞吐量约为239.58 MiB/s。这个结果符合两种工作模式的预期差异，因为 ECB 各分组可独立处理，而 CBC 在加密时需要额外进行链式异或，所以吞吐量略低于ECB。

![自检与吞吐量测试结果](/assets/img/post/ublock/image2.png)

## 四、图像加密与解密

对`zidiao.bmp`做了ECB和CBC两种模式的图像加密与解密，生成文件如下：

| `zidiao.ecb.bmp` | `zidiao.cbc.bmp` |
| :---: | :---: |
| ![zidiao.ecb.bmp](/assets/img/post/ublock/image3.jpeg) | ![zidiao.cbc.bmp](/assets/img/post/ublock/image4.jpeg) |

| `zidiao.ecb.roundtrip.bmp` | `zidiao.cbc.roundtrip.bmp` |
| :---: | :---: |
| ![zidiao.ecb.roundtrip.bmp](/assets/img/post/ublock/image5.jpeg) | ![zidiao.cbc.roundtrip.bmp](/assets/img/post/ublock/image5.jpeg) |

经测试，原图、ECB 解密结果、CBC 解密结果三者SHA256完全一致。

![SHA256 校验结果](/assets/img/post/ublock/image6.png)

## 五、流程图

![流程图](/assets/img/post/ublock/image7.png)

## 写在最后

这是一段奇妙的学习经历，在学习密码学导论的时候我只是“略懂”分组密码的实现原理，能说个大概，但真让我自己动手搞一个出来，还是十分困难的。密码工程这门课给我提供了这个机会，让我得以在奇妙的大语言模型的辅助下窥得一丝密码学的真谛。万幸，uBlock提供了完整的代码参考，让我不用从设计文档开始从头构建。做事就做全面，我把习惯上的软件工程思路带到了这次实现中，优化了CLI的处理逻辑，添加了自定义的异常类，使用CMake这种现代化的构建方式来进行编译和组织文件。不管怎么说，看着这样一个“作业”有模有样地做出来了，还是很有成就感的。依照习惯，我把它上传到了github上：[https://github.com/lamaper/lmpr-uBlock](https://github.com/lamaper/lmpr-uBlock)，希望有朝一日我能带着对密码学更深入的了解去重构它吧。抱着学习的心态去完成大作业总能收获很多，感谢老师能提供这个机会，“push”我们去完成这些工作，不然我们可能永远只会纸上谈兵，且由于惰性心理永远不会真正开始实践。

## 参考文献

- 吴文玲,张蕾,郑雅菲,等.分组密码uBlock[J].密码学报, 2019, 6(6):14.DOI:10.13868/j.cnki.jcr.000334.
- 高莹,汪龙昕,田蕾,等.分组密码uBlock算法快速软件实现[J].国防科技大学学报,2024,46(6):96-106.
- 李晓丹,吴文玲,张丽.uBlock类结构最优向量置换的高效搜索[J].计算机研究与发展, 2022(010):059.DOI:10.7544/issn1000-1239.20220485.
