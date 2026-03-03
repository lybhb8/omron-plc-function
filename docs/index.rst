=================================
CX-Programmer 6.1 功能块 操作手册
=================================

2023 年 4 月修订

关于本手册:
-----------

本手册描述功能块及 6.1 版本的 CX-Programmer 与 CP1H CPU 单元和 3.0
版本以上的 CS1-H、 CJ1-H、CJ1M CPU
单元一同使用时的相关功能，并包含下一页所述的部分。

6.1 版本的 CX-Programmer
是允许个人计算机被当作功能块编程设备，并可用于支持功能块的 SYSMACCS
系列和 CJ 系列 CPU 单元的软件。6.1 版本的 CX-Programmer
功能块功能已作了改进本手册仅描述与功能块相关的 6.1 版本的
CX-Programmer。对于与功能块无关的操作，请参阅 CX-Programmer
操作手册（附带，样本编号 W437）。本手册亦提供 CS1-H、 CJ1-H、 CJ1M 和
CP1H CPU 单元中仅与功能块相关的信息。其它信息请参阅 CS/CJ/CP 系列手册。

请在尝试安装或操作 6.1 版本 CX-Programmer 或 CS1-H、CJ1-H、CJ1M 或 CP1H
CPU
单元之前仔细阅读本手册及相关手册并确保理解其中提供的信息。必须阅读以下章节中提供的注意事项。

与 6.1 版 CX-Programmer 有关的手册
----------------------------------

.. raw:: html

   <html>

.. raw:: html

   <body>

.. raw:: html

   <table>

.. raw:: html

   <tr>

.. raw:: html

   <td>

名称

.. raw:: html

   </td>

.. raw:: html

   <td>

样本编号

.. raw:: html

   </td>

.. raw:: html

   <td>

内容

.. raw:: html

   </td>

.. raw:: html

   </tr>

.. raw:: html

   <tr>

.. raw:: html

   <td>

SYSMACWS02-CXPC1-E-V60 6.1版CX-Programmer功能块操作手册
(CS1G-CPUH,CS1H-CPUH, CJ1G-CPU H,CJ1H-CPU H, CJ1M-CPU，CP1H-X
CP1H-XA-，CP1H-Y CPU单元）

.. raw:: html

   </td>

.. raw:: html

   <td>

W447 （本手 册）

.. raw:: html

   </td>

.. raw:: html

   <td>

叙述只有6.1版CX-Programmer和CP系列CPU单元或基于
功能块的3.0版以上的CS/CJ系列CPU单元才具备的功能性。

.. raw:: html

   </td>

.. raw:: html

   </tr>

.. raw:: html

   </table>

.. raw:: html

   </body>

.. raw:: html

   </html>

与 CS1-H, CJ1-H, CJ1M CPU 单元有关的手册
----------------------------------------

.. raw:: html

   <html>

.. raw:: html

   <body>

.. raw:: html

   <table>

.. raw:: html

   <tr>

.. raw:: html

   <td>

名称

.. raw:: html

   </td>

.. raw:: html

   <td>

样本编号

.. raw:: html

   </td>

.. raw:: html

   <td>

内容

.. raw:: html

   </td>

.. raw:: html

   </tr>

.. raw:: html

   <tr>

.. raw:: html

   <td>

SYSMACCS系列 CS1G/H-CPU-EV1,CS1G/H-CPU H 可编程控制器 操作手册

.. raw:: html

   </td>

.. raw:: html

   <td>

W339

.. raw:: html

   </td>

.. raw:: html

   <td>

提供了对CS系列PLC的设计、安装、维护和其它基本操作 的概述并作了说明。
包含以下信息： 概述及特性 系统配置 安装及接线 I/O存储器分配 故障排除
将本手册随W394一同使用。

.. raw:: html

   </td>

.. raw:: html

   </tr>

.. raw:: html

   <tr>

.. raw:: html

   <td>

SYSMACCJ系列 CJ1G-CPU,CJ1G/H-CPUH, CJ1G-CPUP,CJ1M-CPU 可编程控制器
操作手册

.. raw:: html

   </td>

.. raw:: html

   <td>

W393

.. raw:: html

   </td>

.. raw:: html

   <td>

提供了对CS系列PLC的设计、安装、维护和其它基本操作 的概述并作了说明。
包含以下信息： 概述及特性 系统配置 安装及接线 I/O存储器分配 故障排除

.. raw:: html

   </td>

.. raw:: html

   </tr>

.. raw:: html

   <tr>

.. raw:: html

   <td>

SYSMACCS/CJ系列 CS1G/H-CPU-EV1,CS1G/H-CPUH, CJ1G-CPU,CJ1G/H-CPUH,
CJ1G-CPUP,CJ1M-CPU 可编程控制器 编程手册

.. raw:: html

   </td>

.. raw:: html

   <td>

W394

.. raw:: html

   </td>

.. raw:: html

   <td>

将本手册随W394一同使用。
叙述了要使用CS/CJ系列PLC的功能而须进行的编程和其它 方法。 包含以下信息：
编程 任务 文件存储器 其它功能

.. raw:: html

   </td>

.. raw:: html

   </tr>

.. raw:: html

   <tr>

.. raw:: html

   <td>

SYSMACCS/CJ系列 CS1G/H-CPU-EV1,CS1G/H-CPUH, CJ1G-CPU,CJ1G/H-CPUH,
CJ1G-CPU P, CJ1M-CPU 可编程控制器 指令参考手册

.. raw:: html

   </td>

.. raw:: html

   <td>

W340

.. raw:: html

   </td>

.. raw:: html

   <td>

将本手册随W339或W393一同使用。
叙述了CS/CJ系列PLC所支持的梯形图编程指令。
编程时，将本手册随操作手册（CS1：W339或CJ1：W393）
和编程手册（W394）一同使用。

.. raw:: html

   </td>

.. raw:: html

   </tr>

.. raw:: html

   </table>

.. raw:: html

   </body>

.. raw:: html

   </html>

内容概述
--------

| 第 1 章介绍了 CX-Programmer 功能块的功能性，并说明了非功能块版本的
  CX-Programmer 中所不包含的特性。
| 第 2 章提供了使用功能块时的参考规格，包括功能块、实例和所兼容的 PLC
  的规格，还有使用注意事项和指南。
| 第 3 章叙述了在 CX-Programmer 上创建功能块的步骤。
| 附录提供了关于数据类型、结构文本规格和外部变量的信息。

面向的读者
~~~~~~~~~~

本手册是为下列人员编写的，他必须具有电气系统知识
（电气工程师或同等水平者）。

• 从事 FA 系统安装的人员。 • 从事 FA 系统设计的人员。 • 从事 FA
系统及设备管理的人员。

.. raw:: html



.. toctree::
      :maxdepth: 2
      :caption: Contents:

      introduction
    