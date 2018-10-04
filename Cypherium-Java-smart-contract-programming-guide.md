Token is a digital currency,like Bitcoin or Ethereum.It's easy to write your own tokens with Cypherium's java smart contract.These tokens are built on blockchain.Representing the digital assets you own,which you can also transfer to others.Now let's see how to create such a token.

# Prepare：
1. Download sample code. https://github.com/cypherium/ContractExample  
Introduction to the Standard Directory Layout:
```
├── client              
│   ├── cypher          //Executable file cypher
│   ├── jdk 1.8+        //Java Development Kit 1.8+
│   ├── genesis.json    //Initialize the files needed for the genesis block
│   ├── db              //Custom database directory
│   └── executable_file 
│       ├── Linux
│       │    └── cypher
│       ├── Mac
│       │    └── cypher
│       └── Windows
│            └── cypher
├── file2str            //Generate a binary string tool from the class file
│   ├── file2str.go     //Tool source
│   ├── Linux
│   │   └── file2str
│   ├── Mac
│   │   └── file2str
│   └── Windows
│       └── file2str.exe
└── src
    ├── HelloWorld.java //Java smart contract
    ├── index.html      //Contract deployment page
    └── web3.js
```
The next steps are performed in the `ContractExample/client` directory. 

Please copy the appropriate executable cypher to the `ContractExample/client` according to your operating system, such as:
```
cp executable_file/Mac/cypher ./
```
2. Initialize the node's genesis block.The parameter datadir is your custom database directory, such as db.
```
./cypher --datadir db init genesis.json
```
3. Start node。
```
./cypher --datadir db --networkid 123666 --port 7000 --rpcport 8000  --rpc --rpccorsdomain "*" --rpcaddr 0.0.0.0
``` 
4. Start the js interactive interface of the node (using the ipc file from the previous step):
```
./cypher attach db/cypher.ipc
```
5. Create Account。
```
personal.newAccount("your password")
```
6. Please contact us to transfer your test account to some tokens for testing.Email：1643995620@qq.com
7. View your account balance.
```
cph.getBalance("your account address")
```
8. You can transfer the tokens in your account to other accounts by the following method, you need to unlock the account first.
```
personal.unlockAccount("your account")
```
```
cph.sendTransaction(from,to,value,gas,gasPrice,data,nonce,Function)
```
from: String - The address for the sending account.  
to: String - (optional) The destination address of the message, left undefined for a contract-creation transaction.  
value: Number|String|BigNumber - (optional) The value transferred for the transaction in Wei, also the endowment if it's a contract-creation transaction.  
gas: Number|String|BigNumber - (optional) The amount of gas to use for the transaction (unused gas is refunded).  
gasPrice: Number|String|BigNumber - (optional) The price of gas for this transaction in wei, defaults to the mean network gas price.  
data: String - (optional) Either a byte string containing the associated data of the message, or in the case of a contract-creation transaction, the initialisation code.  
nonce: Number -  (optional) Integer of a nonce. This allows to overwrite your own pending transactions that use the same nonce.  
Function - (optional) If you pass a callback the HTTP request is made asynchronous. See this note for details.  
Such as:
```
cph.sendTransaction({from:"from address", to:"to address", value: web3.toWei(0.05, "ether")})
```
9. Use the following command to see how many blocks are consensus.  
```
cph.txBlockNumber
```
# API
ERC-20 is a technical standard used for smart contracts on the Ethereum blockchain for implementing tokens.The clear majority of tokens issued on the Ethereum blockchain are ERC-20 compliant.
Cypherium's token standard interface is as follows:
```java
package javax.cypher;

public final class Cypnet {
    /**
     * Set token information.
     * @param symbol Token symbol
     * @param name Token name
     * @param totalSupply Total number of tokens to be issued.
     * @param _owner 合约拥有者账户地址，传""空时，代表默认为创建者账户地址
     * @return
     */
    public static native boolean setTokenInfo(String symbol, String name, long totalSupply, String _owner);

    /**
     * 获取合约创建者的账户地址。
     * @param addressType can be "caller","self","owner" and other filter
     * @return
     */
    public static native String getAddress(String addressType); 

    /**
     * 查看对应账号的代币余额。
     * @param _address
     * @return
     */
    public static native long balanceOf(String _address);

    /**
     * 修改指定账户余额。
     * @param _from
     * @param _value
     * @return
     */
    public static native boolean changeBalance(String _from, long _value);

    /**
     * 实现代币交易
     * @param _from
     * @param _to
     * @param _value
     * @return
     */
    public static native boolean transfer(String _from, String _to, long _value);

    /**
     * 设置键值对。
     * @param _key
     * @param _value
     * @return
     */
    public static native boolean setState(String _key, String _value);

    /**
     * 通过键获取值。
     * @param _key
     * @return
     */
    public static native String getState(String _key);

    static {
    }
}
```
# Create contract
现在我们来开始编写第一个[Java智能合约](https://github.com/cypherium/ContractExample/blob/master/src/HelloWorld.java)，代码如下：  
Now let's start creating the first Java smart contract.The code is as follows:
```java
import javax.cypher.Cypnet;

public class HelloWorld {
    public static void main(String[] args) {
        long totalSupply = 10000;
        //我们创建一个 符号为Hello,名称为Hello world,发行总量为10000的代币。
        Cypnet.setTokenInfo("Hello", "Hello world", totalSupply, "");
        //把发行的代币全都给合约创建者
        Cypnet.changeBalance("caller", totalSupply);
        System.out.println("Hello");
    }

    public static String transfer(String _to, long _value) {
        long n = Cypnet.balanceOf("caller");
        if (n < _value) {
            //throw new Exception("Insufficient balance");
            return "Insufficient balance";
        }
        Cypnet.transfer("caller", _to, _value);
        return null;
    }

    public static String getValue(String skey) {
        String s = Cypnet.getState(skey);
        return s;
    }

    public static String setValue(String skey, String sValue) {
        Cypnet.setState(skey, sValue);
        return "ok";
    }
}
```
简单解释下，我们定义了一个名为HelloWorld的合约，main方法是Java应用程序的入口方法，导入Cypnet类。  
Briefly explain,We have defined a contract called HelloWorld.The main method is the entry method for Java applications.Import the Cypnet class.
# Compile contract
1. 我们来把HelloWorld.java编译成字节码文件HelloWorld.class。编译命令如下：  
Then we compile HelloWorld.java into a bytecode file called HelloWorld.class.The compile command is as follows:
```
javac -cp jdk/classes ../src/HelloWorld.java
```
2. 给[file2str](https://github.com/cypherium/ContractExample/tree/master/file2str)赋上权限。
```
chmod -R 777 ../file2str
```
3.根据操作系统，选择合适的`file2str`，将 HelloWorld.class文件转成16进制字符串的命令 file2str HelloWorld.class，如Mac版为：
```
../file2str/Mac/file2str ../src/HelloWorld.class
```
会看到生成的二进制字符串：
```
0xcafebabe00000036005a0a001a002d05000000000000271008002e08002f0800300a003100320800330a003100340800350800360a00310037090038003908003a0a003b003c0a0031003d0a0031003e08003f0a003100400800410800420a003b00430800440800450700460700470100063c696e69743e010003282956010004436f646501000f4c696e654e756d6265725461626c650100046d61696e010016285b4c6a6176612f6c616e672f537472696e673b29560100087472616e73666572010027284c6a6176612f6c616e672f537472696e673b4a294c6a6176612f6c616e672f537472696e673b01000d537461636b4d61705461626c6501000867657456616c7565010026284c6a6176612f6c616e672f537472696e673b294c6a6176612f6c616e672f537472696e673b01000873657456616c7565010038284c6a6176612f6c616e672f537472696e673b4c6a6176612f6c616e672f537472696e673b294c6a6176612f6c616e672f537472696e673b01000967657456616c75653101001428294c6a6176612f6c616e672f537472696e673b01000967657456616c75653201000a536f7572636546696c6501000f48656c6c6f576f726c642e6a6176610c001b001c01000548656c6c6f01000b48656c6c6f20776f726c640100000700480c0049004a01000663616c6c65720c004b004c0100047465737401001048656c6c6f20776f726c6420746573740c004d004e07004f0c0050005101001448656c6c6f20776f726c6420436f6e74726163740700520c005300540c005500250c00560057010014496e73756666696369656e742062616c616e63650c00210058010004414141410100026f6b0c0053005901000973647364736473646401000331303001000a48656c6c6f576f726c640100106a6176612f6c616e672f4f626a6563740100136a617661782f6379706865722f4379706e657401000c736574546f6b656e496e666f01003a284c6a6176612f6c616e672f537472696e673b4c6a6176612f6c616e672f537472696e673b4a4c6a6176612f6c616e672f537472696e673b295a01000d6368616e676542616c616e6365010016284c6a6176612f6c616e672f537472696e673b4a295a0100087365745374617465010027284c6a6176612f6c616e672f537472696e673b4c6a6176612f6c616e672f537472696e673b295a0100106a6176612f6c616e672f53797374656d0100036f75740100154c6a6176612f696f2f5072696e7453747265616d3b0100136a6176612f696f2f5072696e7453747265616d0100077072696e746c6e010015284c6a6176612f6c616e672f537472696e673b2956010008676574537461746501000962616c616e63654f66010015284c6a6176612f6c616e672f537472696e673b294a010028284c6a6176612f6c616e672f537472696e673b4c6a6176612f6c616e672f537472696e673b4a295a0100042849295600210019001a0000000000070001001b001c0001001d0000001d00010001000000052ab70001b100000001001e000000060001000000030009001f00200001001d00000068000500040000003414000240120412051f1206b800075712081fb8000957120a120bb8000c57b2000d120eb6000f120ab800104eb2000d2db6000fb100000001001e0000002200080000000500040008000f00090016000b001e000c0026000e002c000f003300100009002100220001001d0000007a00040006000000351208b80011370416041f949c00061212b012082a1fb8001357120ab800104eb2000d2db6000f1214b800104eb2000d2db6000f01b000000002001e0000002600090000001400070015000e0017001100190019001b001f001c0026001e002c001f003300210023000000070001fd001100040009002400250001001d0000002300010002000000072ab800104c2bb000000001001e0000000a000200000025000500260009002600270001001d0000002500020002000000092a2bb8000c571215b000000001001e0000000a0002000000290006002a0009002800290001001d0000004e0002000100000019033b1a112710a20010b2000d1ab60016840001a7ffef1217b000000002001e0000001600050000003e000200400009004100100042001600440023000000070002fc000201130009002a00290001001d0000001b00010000000000031218b000000001001e000000060001000000470001002b00000002002c
```
4. 部署合约  
我们需要用`Chrome`浏览器打开部署调用页面ContractExample/src/index.html
如下：    
![](http://ofngo1cge.bkt.clouddn.com/java_contract_init.png)

如果使用的是其他浏览器，直接打开会有跨域请求问题，所以需要使用http-server来部署该页面,需要自行先安装node和npm，再安装http-server，请依次执行以下命令：
```
npm install http-server -g 

npm i http-server

yarn -g http-server
```
进入到CypherTestNet/web3-cypher.js目录下，执行
```
http-server
```
用浏览器访问http://127.0.0.1:8080  把刚生成的二进制字符串粘到Java contract bytecode文本框。  
在From Account账户有余额的情况下，点击Deploy按钮后，会把您的java合约部署到区块链中。并会弹出合约地址信息。    
<!-- <img src="http://ofngo1cge.bkt.clouddn.com/deploy_submitted.png" width="100%" height="100%" /> -->
并会弹出合约地址信息。
<!-- ![](http://ofngo1cge.bkt.clouddn.com/contract_address.png) -->
点击Get contract info按钮获取区块链中的合约信息。  
<!-- ![](http://ofngo1cge.bkt.clouddn.com/contract_info.png) -->
在文本框中输入转账金额，并点击Transfer按钮，付款方就会向收款方转账。  
<!-- ![](http://ofngo1cge.bkt.clouddn.com/transfer.png) -->
点击From's Balance按钮查看付款账户的余额。  
<!-- ![](http://ofngo1cge.bkt.clouddn.com/from_balance.png) -->
点击To's Balance按钮查看收款账户的余额。  
<!-- ![](http://ofngo1cge.bkt.clouddn.com/to_balance.png) -->

Click "Deploy" button to deploy the contract to the blockchain.  
Click "Get contract info" button to see the contract info.  
Click "From's Balance" button to see the payer's balance.  
Click "To's Balance" button to see the payee's balance.  
Enter the transfer amount in the text box,and click "Transfer" button to make the payer transfer money to the payee.  

# View deploy contract page
接下来，我们来看看部署调用页面的流程。  
1. web3如何调用java方法
ABI全称Application Binary Interface, 是调用智能合约函数以及合约之间函数调用的消息编码格式定义,也可以理解为智能合约函数调用的接口说明. 类似Webservice里的SOAP协议一样；也就是定义操作函数签名，参数编码，返回结果编码等。使用ABI协议时必须要求在编译时知道类型,即强类型相关.

如果想调用HelloWorld.java中的函数，需要把该函数追加到abi变量中，按照现有格式即可。比如说，我们想要调用HelloWorld.java中的getValue方法，就要把以下内容追加到abi变量中。
```
var abi=
...
,
{
        "constant":false,        //方法修饰符,false表示函数内可以修改状态变量
        "inputs":[               //方法入参，数组里的每个对象都是一个参数说明
            {
                "name":"skey",   //第一个参数的名字
                "type":"bytes32" //第一个参数的类型
            }
        ],
        "outputs":[              //方法返回值，数组里的每个对象都是一个参数说明
            {
                "name":"value",  //第一个参数的名字
                "type":"bytes32" //第一个参数的类型
            }
        ],
        "name":"getValue",       //方法名
        "payable":false,
        "stateMutability":"nonpayable",
        "type":"function"        //方法类型：function,constructor,fallback,event
    }
]
```
uint<M>:M为integer类型代表M bits,0 < M <= 256, M % 8 == 0，如uint32，uint8,uint256。  
int<M>:同上。同为从8到256位的无符号整数。  
uint和int:整型，分别是uint256和int256的别名。这也是上面的例子中函数参数类型是uint，转sha3码时要变成uint256的原因。  
address:地址，20个字节，160bits，一个Ethereum地址，地址的类型也可以有成员作为所有合约的base。  
bool:布尔类型，1个字节，true：1，false:0。  
bytes<M>:固定大小的字节数组，0<M<=32,byte都是bytes1的别名。  
bytes:动态分配大小字节数组。不是一个值类型。  
String:动态大小UTF8编码的字符串,不是一个值类型。  
尽量少用string。  
2. 如何发布合约  
web3.js对合约的操作进行了封装。发布合约时，可以使用web3.cph.contract的new方法。
部署过程中需要主要的是，new方法的回调会执行两次，第一次是合约的交易创建完成，第二次是在某个地址上完成部署。需要注意的是只有在部署完成后，才能进行方法该用，否则会报错TypeError: javaContract.add is not a function。
