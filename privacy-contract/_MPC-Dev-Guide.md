<!-- TOC -->

- [MPC编程指南](#mpc编程指南)
    - [隐私合约](#隐私合约)
        - [隐私计算对象](#隐私计算对象)
        - [隐私计算函数](#隐私计算函数)
        - [使用范例](#使用范例)
        - [编译](#编译)
    - [隐私数据服务SDK](#隐私数据服务sdk)
        - [MPC回调接口](#mpc回调接口)
        - [接口定制说明](#接口定制说明)
        - [更多示例](#更多示例)
    - [隐私客户端SDK](#隐私客户端sdk)
        - [发起计算](#发起计算)
        - [获取任务ID](#获取任务id)
        - [获取交易回执](#获取交易回执)
        - [获取结果密文](#获取结果密文)
        - [获取结果明文](#获取结果明文)
        - [其他](#其他)

<!-- /TOC -->
----------------
# MPC编程指南

## 隐私合约

**隐私合约**是 [PlatON](%5bChinese-Simplified%5d+%e5%bf%ab%e9%80%9f%e6%8c%87%e5%8d%97) 上一种特殊的 MPC 合约，使用`C++`语言进行开发，运行在 PlatON 节点的MPC计算虚拟机（MPC VM）里。隐私合约借助 PlatON 平台安全多方计算（MPC）的能力，实现了对计算数据的隐私保护。

说明：当前版本仅提供两方安全计算的隐私合约编写的规范，三方及多方隐私计算计算版本将陆续推出。

### 隐私计算对象

PlatON底层封装了对隐私计算对象，用来承接隐私数据，目前仅仅支持整型隐私计算对象，即**emp::Integer**，并提供了一些构造方法，将基础数据类型转化为隐私对象，然后对隐私对象进行运算操作实现隐私计算逻辑。 
- 构造方法：
```
	Integer(const int8_t& value, int party = PUBLIC);
	Integer(const int16_t& value, int party = PUBLIC);
	Integer(const int32_t& value, int party = PUBLIC);
	Integer(const int64_t& value, int party = PUBLIC);
	
   //长整数构造，length表示位数，str表示十进制整数
	Integer(int length, const string& str, int party = PUBLIC);
```
在提供的构造方法中，支持将8位、16位、32位、64位整型以及其他任意长度的整型转化为隐私计算对象，并指定对应的参与方，目前参与方只能为`emp::ALICE`或`emp:BOB`。 如声明32位有符号整型隐私计算对象方式如下：

```cpp
    int32_t in=123;
    emp::Integer v1(in, emp::ALICE); //声明Alice 隐私计算变量
    emp::Integer v2(in, emp::BOB);   //声明Bob 隐私计算变量
```
- 操作符：
```
    //位运算
	Integer operator<<(int shamt)const;
	Integer operator>>(int shamt)const;
	Integer operator<<(const Integer& shamt)const;
	Integer operator>>(const Integer& shamt)const;
	
	//算术
	Integer operator+(const Integer& rhs)const;
	Integer operator-(const Integer& rhs)const;
	Integer operator-()const;
	Integer operator*(const Integer& rhs)const;
	Integer operator/(const Integer& rhs)const;
	Integer operator%(const Integer& rhs)const;
	
	//逻辑运算
	Integer operator&(const Integer& rhs)const;
	Integer operator|(const Integer& rhs)const;
	Integer operator^(const Integer& rhs) const;
```
对整型隐私对象`emp::Integer`提供了位运算、算术运算和逻辑运算的接口，使用方式如下：
```
    int32_t in=123;
    emp::Integer v1(in, emp::ALICE); 
    emp::Integer v2(in, emp::BOB);  
    emp::Integer ret1 = v1 << 1;     
    emp::Integer ret2 = v1 + v2;      
    emp::Integer ret3 = (v1 & v2);    
```

- 运算方法：

```
	//比较emp::Integer大小
	Bit geq(const Integer & rhs) const;
	//判断两个emp::Integer是否相等
	Bit equal(const Integer & rhs) const;
	//将emp::Integer取绝对值
	Integer abs() const;
```
对整型隐私对象`emp::Integer`提供了比较大小和绝对值运算接口，如比较两个整型隐私对象的差值做绝对值运算如下：
``` 
    int32_t in=123;
    emp::Integer v1(in, emp::ALICE); 
    emp::Integer v2(in, emp::BOB);  
    emp::Integer ret1 = (v1 - v2).abs()
```
- 取值
```
	string reveal_string(int party = PUBLIC) const;
	int64_t reveal(int party = PUBLIC) const;
	uint64_t reveal_uint(int party = PUBLIC) const;
```
用于取出隐私对象中的值，转为相应的基础类型，使用方式如下：
```
    int32_t in=123;
    emp::Integer v1(in, emp::ALICE); 
    emp::Integer v2(in, emp::BOB); 
    emp::Integer ret1 = (v1 - v2).abs()
    int32_t ret = ret1.reveal()  
```
- 其他
```
    int size() const;                        //计算隐私对象的位数
	Bit& operator[](int index);              //取index上的值
	const Bit & operator[](int index) const; //取index上的值常量
```
完整的隐私计算对象`emp::Integer`头文件可在[这里](https://github.com/kelvinskk/emp-tool/blob/8d86e41a8f5e234465698fe4da4a6730cf4e0cee/include/integer.h)查看。

***注意*** :
- 隐私计算运算类型变量运算要求Alice和Bob在同类型、同长度的条件下进行，否则计算报错。
- 隐私计算运算类型变量运算要求计算双方，一个为Alice角色，另一个为Bob角色，否则计算无法进行。

### 隐私计算函数

计算逻辑的实现函数，输入参数为2个，参数1为Alice的输入，参数2为Bob的输入，暂时不支持更多参数。

- 函数定义原型：

```cpp
return_type function_name(declare_type in1, declare_type in2)
```
参数说明：
```
in1:           Alice方数据
in2:           Bob方的数据
declare_type:  入参类型
return_type:   返回类型
```
**注意：**

1. 入参类型和返回类型要求：
   - C++基础类型：char, unsigned, int, short, long, char, float, double等；
   - 字符串： std::string ；
   - 自定义类型：[protobuf](#依赖组件) 定义的消息类型；
   
2. 输入参数和返回值全部使用 [protobuf](#依赖组件) 编码，包括基础类型，string，自定义类型；
  
3. 在[MPC Java SDK] 的数据服务程序中，已经完成了基本数据类型的 `protobuf` 打包和解包处理。


### 使用范例

- 范例一：编写一个输入和返回为基础类型的隐私计算函数如下：
```cpp
#include "integer.h"    

/**
* 比较Alice与Bob输入的大小
*/
bool YaoMillionairesProblem(int in1, int in2) {
    emp::Integer alice(in1, emp::ALICE);  	// Alice输入
    emp::Integer bob(in2, emp::BOB);       	// Bob输入
    int ret = (alice - bob).reveal();      	// 执行比较大小，并获取比较结果
    return ret >= 0;
} 
```

- 范例二：编写一个带有`protobuf`自定义类型的隐私计算函数如下：
```
#include "msg.pb.h"
#include "integer.h"   

/**
* 对Alice输入的Foo对象字段item1、item2分别和Bob的输入值in2进行绝对值运算，返回计算后的Foo对象
*/
Foo foo_abs(const Foo& in1, int32_t in2){
    Foo Foo = in1;
    emp::Integer item1(in1.item1(), emp::ALICE);    //Alice输入item1
    emp::Integer item2(in1.item2(), emp::ALICE);    //Alice输入item2
    emp::Integer v2(in2, emp::BOB);                 //Bob输入
    emp::Integer ret1 = (item1 - v2).abs();         //将Alice输入item1与Bob的输入做隐私计算后取绝对值
    emp::Integer ret2 = (item2 - v2).abs();         //将Alice输入item2与Bob的输入做隐私计算后取绝对值
    foo.set_item1(ret1.reveal());                   //重置item1
    foo.set_item2(ret2.reveal());                   //重置item2
    return foo;                                     
}
```
其中Foo定义如下：msg.proto
```protobuf
syntax = "proto3";
message Foo {
    int32 item1 = 1;
    int32 item2 = 2;
    string info = 3;
};
```
在隐私合约中使用自定义类型的引用之前，需要将`proto`文件编译生成`msg.pb.h`、`msg.pb.cc`、`Msg.java` 三个文件,其中`msg.pb.h`作为隐私合约编写的头文件，`msg.pb.cc`、`Msg.java`在`plang`编译隐私合约时分别通过参数`-protobuf-cc`、`-protobuf-java`指定参与编译，且`Msg.java`在数据输入端和计算发起端时候需要引入。`proto`编译方式如下：

```bash
$ protoc msg.proto --cpp_out=./ --java_out=./ -I{path/to/protobuf/include}
```
其中 `{path/to/protobuf/include}`需替换为`protobuf`安装头文件路径。


### 编译

隐私合约使用 `plang` 编译器编译。更多使用方法参考[plang编译器使用手册](https://github.com/PlatONnetwork/privacy-contract-compiler/blob/master/README.md)。

完整的隐私合约项目除了包含新编写的 `foo_sample.cpp` 文件还应包含 `protobuf` 生成的文件和 `integer.h` 头文件。

`plang` 编译器编译合约命令如下：

```bash
$ ./plang foo_sample.cpp -mpcc foo_contract.cpp -java-code ./ -config ./config.json  -protobuf-cc ./msg.pb.cc -protobuf-java ./Msg.java
```

**参数：**

- `foo_sample.cpp` ：隐私合约源代码文件
- `-mpcc`：指定输出文件名。示例中为：当前目录下 `foo_contract.cpp`
- `-java-code`：指定输出 java 代码文件地址。示例中为：当前目录（./）
- `-config`：指定配置文件。示例中为：当前目录下 `config.json`
- `-protobuf-cc`：指定 protobuf 编译出来的 cc 源文件。示例中为：当前目录下 `msg.pb.cc`
- `-protobuf-java`：指定 protobuf 编译出来的 java 源文件。示例中为：当前目录下 `Msg.java`

`config.json` **配置文件** 如下：

```bash
{
     "invitor":"0x9a568e649c3a9d43b7f565ff2c835a24934ba447",
     "parties":["0x9a568e649c3a9d43b7f565ff2c835a24934ba447", "0xce3a4aa58432065c4c5fae85106aee4aef77a115"],
     "method-price":{"foo_abs":200},
     "profit-rules":{"0x9a568e649c3a9d43b7f565ff2c835a24934ba447":1, "0xce3a4aa58432065c4c5fae85106aee4aef77a115":2},
     "urls":{"0x9a568e649c3a9d43b7f565ff2c835a24934ba447":"DirectNodeServer:default -h 127.0.0.1 -p 10001",
             "0xce3a4aa58432065c4c5fae85106aee4aef77a115":"DirectNodeServer:default -h 127.0.0.1 -p 10002"}
}
```

配置文件字段简述：

- `invitor` ：计算发起方地址，parties 之一
- `parties`：计算参与方地址列表，目前只支持两方参与
- `method-price`：为每个合约函数定价
- `profit-rules`：利润分配比例
- `urls`：计算参与方MPC服务地址信息。其值为json对象，值的key为计算参与方地址；值的value为字符串，用来设置MPC服务地址信息，其中 `DirectNodeServer` 固定，`-h` 和 `-p` 分别为节点地址和MPC服务端口。MPC端口在[这里](%5bChinese-Simplified%5d-%e7%a7%81%e6%9c%89%e7%bd%91%e7%bb%9c#为节点启用MPC功能)设定。

**提示**：

当计算参与方不在一台物理机器上并且开启防火墙时，配置文件中 `urls` 指定的节点MPC服务端口若未设置对外开放将无法访问。此时，需要设置防火墙策略以允许访问，或者在测试环境下关闭防火墙。


**输出：**

```
编译IR字节码： foo_sample.cpp.bc
隐私合约(wasm)： foo_contract.cpp
JAVA数据接入代理代码： 当前java目录生产java sdk代理代码
```

## 隐私数据服务SDK
隐私数据服务SDK提供给隐私数据参与方使用，基于该SDK可以为MPC计算提供数据源，并最终获取计算上链，使用隐私数据服务SDK，只需要实现MPC回调接口类即可。

### MPC回调接口

```java
public interface MpcCallbackInterface {
    public byte[] input(final InputRequestPara para);                    // data input
    public void error(final InputRequestPara para, ErrorCode error);     // error notify
    public void result(final InputRequestPara para, final byte[] data);  // result notify
}
```
在用`plang`生成的客户端代码中会生成该接口的实现类，如下：
```
abstract class MpcCallbackBase_fbbf2d8c40e87f406991b1d40bdd94dd implements MpcCallbackInterface {
        public abstract byte[] inputImpl(final InputRequestPara para);
        
        public byte[] input(final InputRequestPara para) {
            // TODO: do what you want to do, before call inputImpl
            return inputImpl(para);
        }

        public void error(final InputRequestPara para, ErrorCode error) {
            // TODO: do what you want to do

        }

        public void result(final InputRequestPara para, final byte[] data) {
            // TODO: do what you want to do
        }
 }
```

方法使用说明：
```
input:  通过inputImpl方法传入数据参与计算的数据，可以直接通过ret_value给基础类型赋值，或者通过builder.set_XXX给 message 结构体进行赋值；
error:  计算过程出现的错误会通过该接口返回，用户可以在这里对错误信息进行处理；
result：目前在计算参与Bob方能够通过该接口获得计算结果，其中`data`是明文的16进制串;
```

### 更多示例
参考[MPCSamples.java](../../samples/mpc-data-sdk-client/src/main/java/net/platon/vm/mpc/MPCSamples.java)

## 隐私客户端SDK

说明：以下涉及的方法均在由`plang`编译获得代理类`ProxyXXX.java`中使用。

### 发起计算

```java
public String startCalc(Method method)
public String startCalc(Method method, int retry)
```
函数功能：
 * 通过该方法发起计算，并返回交易hash，根据该交易hash，可以获取计算任务ID、交易回执、结果密文等。

参数说明：

* `method` 发起计算调用的方法，Method定义在生成的代理类中；
* `retry` 重发次数，如果返回为null,会从发交易，直到返回的不为空，或者达到重发次数；默认retry为0;
* 返回交易hash；

### 获取任务ID

```java
public String getTaskId(String transactionHash)
public String getTaskId(String transactionHash, long timeout)
```
函数功能：
 * 根据交易hash，获取计算任务Id,后续可以通过任务Id查询结果。

参数说明：
* `transactionHash` 发起计算方法`startCalc`返回的交易哈希；
* `timeout` 超时时间，最小0，最大180s；
* 返回值为任务ID；

### 获取交易回执

```java
public TransactionReceipt getTransactionReceipt(String transactionHash);
```
函数功能：
 * 根据交易hash，获取交易回执。

参数说明：
* `transactionHash` 发起计算方法`startCalc`返回的交易哈希；
* 返回交易回执。

**注意：如果计算成功，返回的交易回执中logs参数不为空，否则表示计算失败，如下：**

```
logs: [{
      address: "0xb136a7190dd23c57c1d8f07011174af3bbe3cfe2",
      blockHash: "0x7b59c274d6e4e67cbee9e92e754ada44e6ff88fe4de632680758a3d6eb9eecc0",
      blockNumber: 4977,
      data: "0xf84301b84064396361306232363866376163336339323732313565666234636335653038393339336631376631663336363765656666313664396536653836313866353137",
      logIndex: 0,
      removed: false,
      topics: ["0x9938524d0b7638d8cb06ef86cc46ae3074007aea703ce237efe1470b6bdb5f31"],
      transactionHash: "0x9bbf80f7d976e422472bd3cb3b96eb9fc71116c581da31da5102928db3fe4db3",
      transactionIndex: 0
  }],
```

### 获取结果密文
```java
public String getResultByTransactionHash(String transactionHash)
public String getResultByTransactionHash(String transactionHash, long timeout)
public String getResultByTaskId(String taskId)
public String getResultByTaskId(String taskId, long timeout)
```
函数功能：
 * 根据交易hash或者任务ID，查询计算结果，结果是用计算发起方的公钥加密(ECIES)后的密文。

参数说明：
* `transactionHash` 发起计算方法`startCalc`返回的交易哈希；
* `taskId` `getTaskId`返回的任务ID。
* `timeout` 超时时间，最小0，最大180s。
* 返回计算结果密文


### 获取结果明文
```java
public int getInt32(String cipher)
public long getInt64(String cipher)
// getUInt32 getUInt64 getBool getFloat getDouble getString ... 
public com.abc.sample.Samples.Foo getFoo(String cipher)
// ...
```
函数功能：
* 该类接口将获取到的密文进行解密之后转换为相应的基本类型，或者自定义的`protobuf`结构体。其中基本类型的的转换在`mpc-proxy-sdk`中已经进行封装，而自定义的`protobuf`结构体的转换在`plang`编译获得的java文件中生成，可以直接使用。
  

参数说明：
* `cipher` 密文字符串。
* 返回基本类型或结构体。

**注意：由于该方法中需要将密文解析为明文，需要计算发起方才能通过该方法获取明文，非计算发起方调用此方法会因无法解密而报错！**

### 其他
```java
public static void showMethodMap()
```
函数功能：     
* 显示函数方法名，函数原型，函数枚举。


```java
public String getPlainText(String cipher)
```
函数功能：     
* 传入密文，获取结果明文(16进制字符串)。这个在知道私钥和密文的情况下即可使用。