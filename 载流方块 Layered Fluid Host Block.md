# Quanta-Millibucket Unified Fluid Unit 层—毫桶统一流体单位

**Quanta-Millibucket Unified Fluid Unit**, abbreviated as **Q-mB Unified Unit**, symbolled as **QB**, is a high-precision fluid unit used for the Layered Fluid Host Block. Its purpose is to avoid floating-point arithmetic when handling fluid quantities.

## Definition

The size of **1 QB** is defined as **1 / 72,072,000 of 1 B**.

The conversion relationships with commonly used fluid units are as follows:

- **1 B** = 1000 mB = 8 layers (typical case) = **72,072,000 QB**
- **1 mB** = 0.001 B = **72,072 QB**
- **1 layer (typical case)** = 125 mB = **9,009,000 QB**

## Rationale

The reason **1 B = 72,072,000 QB** is that **72,072,000** is the least common multiple (LCM) of **1 through 16** and **1000**. Here, **1–16** represents the possible range of *Quanta Per Block*. Because of this design, **QB** can support fluid blocks whose maximum layer count is **not equal to 8**, such as *liquid concrete* in *Immersive Engineering*.

## Usage Notes

At the current stage, **QB is only used internally at the lowest level**. Normal gameplay does **not** require understanding this unit.

**For developers:**  
Because QB values are very large, using `int` carries a risk of overflow. It is **strongly recommended to use** **`long`** **long** for storing and operating on QB values.

# Layer (Quanta) 层

**Layer** (also called **Quanta**) is a fluid unit that represents the **smallest indivisible unit of fluid** within a fluid block or a Layered Fluid Host Block (including fluidlogged blocks). In most common cases, **8 layers of fluid constitute one complete fluid block**.

## Specification

### English Terminology

When describing **conventional fluid blocks** (i.e. blocks inheriting from `BlockFluidBase` or `BlockLiquid`) or **fluidlogged blocks**, the English term **Quanta** is typically used instead of *Layer*.  
This convention comes from **Forge source code** and the **Fluidlogged API** mod.

When describing **non-standard fluid blocks** or **other Layered Fluid Host Blocks**, the term **Layer** should be used instead of *Quanta*. A typical example is **Snow**.

### Unit Conversion

For the vast majority of the Layered Fluid Host Block and fluid blocks, **one layer equals 125 mB**. Therefore, unless otherwise specified, this mod’s documentation uses the following conventions:

- **1 Layer** = 125 mB = **9,009,000 QB**
- **8 Layers** = **1 B**

## Common Misconceptions

When describing fluid propagation, the vanilla term **Level** is frequently encountered. **It is crucial to understand that Level and Layer are distinct concepts.**

- **Level** indicates the *propagation depth* of a fluid, usually **increasing** as the fluid flows away from the source and its amount decreases.
- **Layer** indicates the *amount of fluid present* in a block.

In most cases, Level = (Quanta Per Block) − (Layer Count). For example, a **vanilla water source block** has:

- **Level = 0**
- **Layer Count = 8**

For fluid blocks implemented using `BlockFluidFinite`, the relationship is different:

- **Level = Layer Count**

However, this type of fluid is relatively rare.

# Layered Fluid Host Block 分层流体承载方块

A **Layered Fluid Host Block** (分层流体承载方块), abbreviated as **载流方块** in Chinese, is a type of block capable of storing **one or more fluids** in a **vertically layered structure**.

This concept was originally called a **Permeable Block**. At that stage, the underlying ideas were still vague. During the development of version **v0.2.0**, the concept gradually matured. Based on its actual physical and logical properties, the block type was officially renamed to **Layered Fluid Host Block**.

## Structure

A layered fluid host block stores fluids as **upright square-prism liquid columns** with a defined height range. Its smallest storage unit is the **Layer** (or **Quanta**).

For the same host block type:

- The **thickness of each layer is constant**
- A layer storing the **same fluid** always contains the **same fluid amount** (measured in QB)
- Layers storing **different fluids** may contain different fluid amounts

The full height of a block is divided into **720,720 equal vertical units**. One such unit represents the **minimum height granularity** of a layer. Layers stack vertically to form the block’s total fluid storage space.

Most layered fluid host blocks have **8 layers**, each with a height of **90,090**, which is exactly **\frac{1}{8}** **of a full block**.

For the vast majority of host blocks:

- Each layer stores **9,009,000 QB**
- Which equals **125 mB**

Thus, in most cases: 1 Layer = 125 mB = 9,009,000 QB.

A layered fluid host block can be structurally described using the following properties:

|   English Name   | Chinese Name |               Meaning               |
| :--------------: | :----------: | :---------------------------------: |
|    Max Height    |   最大高度   | Maximum height of the fluid surface |
|    Min Height    |   最低高度   | Bottom height of the liquid column  |
| Height Per Layer |   每层高度   |      Height of a single layer       |
| Amount Per Layer |  每层液体量  |   Fluid amount per layer (in QB)    |
|    Max Layer     |   最大层数   |      Maximum number of layers       |

> Height is mainly used for **fluid flow calculations** and does **not** represent the actual rendered height.

### Common Fluid Blocks and Fluidlogged Blocks

Most fluid blocks are subclasses of `BlockLiquid` or `BlockFluidBase`.  
Their structures satisfy the definition of layered fluid host blocks, and therefore they are considered layered fluid host blocks. Fluidlogged blocks are essentially **fluid blocks embedded inside incomplete blocks**, so their structure is usually identical to the corresponding fluid blocks.

Common fluid blocks can carry **only one type of fluid**. Their layered structure can be described as follows:

|       Name       |       Value (Range)        |              Notes               |
| :--------------: | :------------------------: | :------------------------------: |
|    Max Layers    |            1–16            | Equivalent to *Quanta Per Block* |
|    Max Height    |          720,720           |                                  |
|    Min Height    |             0              |                                  |
| Amount Per Layer | 72,072,000 QB ÷ Max Layers |                                  |

By convention, when describing layers of fluid blocks or fluidlogged blocks, the term **Quanta** is used instead of *Layer*.

The term **Level** is also frequently used when describing fluid propagation, but it has a **different meaning**. It refers to the *propagation level* of fluid flow.

In most cases: Level = Quanta Per Block − Quanta Count.

## History

|    Version    | Changes                                                                                                       |
| :-----------: | :------------------------------------------------------------------------------------------------------------ |
|      0.1      | Introduced the concept of permeable blocks, fully based on block states                                       |
|     0.1.1     | Added interfaces allowing `FluidState` from Fluidlogged API                                                   |
| 0.2.0 alpha.1 | Permeable blocks officially renamed to layered fluid host blocks;<br/>related interfaces completely rewritten |

