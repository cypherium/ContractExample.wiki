Token is a digital currency, like Bitcoin or Ethereum. It's easy to write your own tokens with Cypherium's Java smart contract. These tokens are built on blockchain, representing the digital assets you own, which you can also transfer to others. Now let's see how to create such a token.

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
3. Start node
```
./cypher --datadir db --networkid 123666 --port 7000 --rpcport 8000  --rpc --rpccorsdomain "*" --rpcaddr 0.0.0.0
``` 
4. Start the js interactive interface of the node (using the ipc file from the previous step):
```
./cypher attach db/cypher.ipc
```
5. Create Account
```
personal.newAccount("your password")
```
6. Please contact us to transfer your test account to some tokens for testing. Email：contact@cypherium.io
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
     * @param _owner contract owner's account address, "" for a default address
     * @return
     */
    public static native boolean setTokenInfo(String symbol, String name, long totalSupply, String _owner);

    /**
     * Get the addresss of the contract owner
     * @param addressType can be "caller","self","owner" and other filter
     * @return
     */
    public static native String getAddress(String addressType); 

    /**
     * Check the balance of an account address
     * @param _address
     * @return
     */
    public static native long balanceOf(String _address);

    /**
     * Change the balance of an account address
     * @param _from
     * @param _value
     * @return
     */
    public static native boolean changeBalance(String _from, long _value);

    /**
     * Make a transaction
     * @param _from
     * @param _to
     * @param _value
     * @return
     */
    public static native boolean transfer(String _from, String _to, long _value);

    /**
     * Set a key value pair
     * @param _key
     * @param _value
     * @return
     */
    public static native boolean setState(String _key, String _value);

    /**
     * Get a key value pair
     * @param _key
     * @return
     */
    public static native String getState(String _key);

    static {
    }
}
```
# Create contract
Let's start creating our first JAVA smart contract (https://github.com/cypherium/ContractExample/blob/master/src/HelloWorld.java), as follows：  
Now let's start creating the first Java smart contract.The code is as follows:
```java
import javax.cypher.Cypnet;

public class HelloWorld {
    public static void main(String[] args) {
        long totalSupply = 10000;
        Cypnet.setTokenInfo("Hello", "Hello world", totalSupply, "");
        Cypnet.changeBalance("caller", totalSupply);
        System.out.println("Hello");
    }

    public static String transfer(String _to, long _value) {
        long n = Cypnet.balanceOf("caller");
        if (n < _value) {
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
# Compile the contract:
Then we compile HelloWorld.java into a bytecode file called HelloWorld.class.The compile command is as follows:
```
javac -cp jdk/classes ../src/HelloWorld.java
```
2. Assign [file2str](https://github.com/cypherium/ContractExample/tree/master/file2str)proper permissions:
```
chmod -R 777 ../file2str
```
3.Choose the proper `file2str` according to your OS, and then use it to convert HelloWorld.class into bytes. file2str HelloWorld.class, belowe is an example of MAC OS：
```
../file2str/Mac/file2str ../src/HelloWorld.class
```
Here are the converted bytes:
```
0xcafebabe00000036005a0a001a002d05000000000000271008002e08002f0800300a003100320800330a003100340800350800360a00310037090038003908003a0a003b003c0a0031003d0a0031003e08003f0a003100400800410800420a003b00430800440800450700460700470100063c696e69743e010003282956010004436f646501000f4c696e654e756d6265725461626c650100046d61696e010016285b4c6a6176612f6c616e672f537472696e673b29560100087472616e73666572010027284c6a6176612f6c616e672f537472696e673b4a294c6a6176612f6c616e672f537472696e673b01000d537461636b4d61705461626c6501000867657456616c7565010026284c6a6176612f6c616e672f537472696e673b294c6a6176612f6c616e672f537472696e673b01000873657456616c7565010038284c6a6176612f6c616e672f537472696e673b4c6a6176612f6c616e672f537472696e673b294c6a6176612f6c616e672f537472696e673b01000967657456616c75653101001428294c6a6176612f6c616e672f537472696e673b01000967657456616c75653201000a536f7572636546696c6501000f48656c6c6f576f726c642e6a6176610c001b001c01000548656c6c6f01000b48656c6c6f20776f726c640100000700480c0049004a01000663616c6c65720c004b004c0100047465737401001048656c6c6f20776f726c6420746573740c004d004e07004f0c0050005101001448656c6c6f20776f726c6420436f6e74726163740700520c005300540c005500250c00560057010014496e73756666696369656e742062616c616e63650c00210058010004414141410100026f6b0c0053005901000973647364736473646401000331303001000a48656c6c6f576f726c640100106a6176612f6c616e672f4f626a6563740100136a617661782f6379706865722f4379706e657401000c736574546f6b656e496e666f01003a284c6a6176612f6c616e672f537472696e673b4c6a6176612f6c616e672f537472696e673b4a4c6a6176612f6c616e672f537472696e673b295a01000d6368616e676542616c616e6365010016284c6a6176612f6c616e672f537472696e673b4a295a0100087365745374617465010027284c6a6176612f6c616e672f537472696e673b4c6a6176612f6c616e672f537472696e673b295a0100106a6176612f6c616e672f53797374656d0100036f75740100154c6a6176612f696f2f5072696e7453747265616d3b0100136a6176612f696f2f5072696e7453747265616d0100077072696e746c6e010015284c6a6176612f6c616e672f537472696e673b2956010008676574537461746501000962616c616e63654f66010015284c6a6176612f6c616e672f537472696e673b294a010028284c6a6176612f6c616e672f537472696e673b4c6a6176612f6c616e672f537472696e673b4a295a0100042849295600210019001a0000000000070001001b001c0001001d0000001d00010001000000052ab70001b100000001001e000000060001000000030009001f00200001001d00000068000500040000003414000240120412051f1206b800075712081fb8000957120a120bb8000c57b2000d120eb6000f120ab800104eb2000d2db6000fb100000001001e0000002200080000000500040008000f00090016000b001e000c0026000e002c000f003300100009002100220001001d0000007a00040006000000351208b80011370416041f949c00061212b012082a1fb8001357120ab800104eb2000d2db6000f1214b800104eb2000d2db6000f01b000000002001e0000002600090000001400070015000e0017001100190019001b001f001c0026001e002c001f003300210023000000070001fd001100040009002400250001001d0000002300010002000000072ab800104c2bb000000001001e0000000a000200000025000500260009002600270001001d0000002500020002000000092a2bb8000c571215b000000001001e0000000a0002000000290006002a0009002800290001001d0000004e0002000100000019033b1a112710a20010b2000d1ab60016840001a7ffef1217b000000002001e0000001600050000003e000200400009004100100042001600440023000000070002fc000201130009002a00290001001d0000001b00010000000000031218b000000001001e000000060001000000470001002b00000002002c
```
4. Deploy the contract
Let's use Chrome to open ContractExample/src/index.html:   
![](http://ofngo1cge.bkt.clouddn.com/java_contract_init.png)

If you are using other browsers, run the following commands to install the dependencies:
```
npm install http-server -g 

npm i http-server

yarn -g http-server
```
Now go to CypherTestNet/web3-cypher.js directory, and run:
```
http-server
```
Go to http://127.0.0.1:8080  paste the converted bytes into the Java contract bytecode field.  
In the case where the From Account has a balance, clicking the Deploy button will deploy your java contract to the blockchain. The contract address information will pop up.  
<!-- <img src="http://ofngo1cge.bkt.clouddn.com/deploy_submitted.png" width="100%" height="100%" /> -->
The contract address information will pop up.
<!-- ![](http://ofngo1cge.bkt.clouddn.com/contract_address.png) -->
Click the Get contract info button to get the contract information in the blockchain. 
<!-- ![](http://ofngo1cge.bkt.clouddn.com/contract_info.png) -->
Enter the transfer amount in the text box and click the Transfer button, the payer will transfer the money to the payee.
<!-- ![](http://ofngo1cge.bkt.clouddn.com/transfer.png) -->
Click the From's Balance button to view the balance of the payment account.
<!-- ![](http://ofngo1cge.bkt.clouddn.com/from_balance.png) -->
Click the To's Balance button to view the balance of the receiving account.
<!-- ![](http://ofngo1cge.bkt.clouddn.com/to_balance.png) -->

Click "Deploy" button to deploy the contract to the blockchain.  
Click "Get contract info" button to see the contract info.  
Click "From's Balance" button to see the payer's balance.  
Click "To's Balance" button to see the payee's balance.  
Enter the transfer amount in the text box,and click "Transfer" button to make the payer transfer money to the payee.  

# View deploy contract page
Next, let's take a look at the process of deploying page.
1.How to call java method on web3
ABI's full name is Application Binary Interface, which is a message encoding format definition that calls a smart contract function and a function call between contracts. It can also be understood as an interface description of a smart contract function call. It is similar to the SOAP protocol in Webservice. When using the ABI protocol, you must define the type at compile time.

If you want to call the function in HelloWorld.java, you need to append the function to the abi variable, according to the existing format. For example, if we want to call the getValue method in HelloWorld.java, we need to append the following to the abi variable.
```
var abi=
...
,
{
        "constant":false,        //false means that the state variable can be modified within the function
        "inputs":[               
            {
                "name":"skey",   
                "type":"bytes32" 
            }
        ],
        "outputs":[              
            {
                "name":"value",  
                "type":"bytes32" 
            }
        ],
        "name":"getValue",       
        "payable":false,
        "stateMutability":"nonpayable",
        "type":"function"        //available types：function,constructor,fallback,event
    }
]
```
uint<M>:M bits,0 < M <= 256, M % 8 == 0, such as uint32, uint8,uint256。  
int<M>:Same as above ???  
uint and int:aliases for uint256 and int256, respectively.  
address:Address, 20 bytes, 160 bits, an Ethereum address, the type of address can also have members as the base for all contracts.  
bool:boolean, 1 byte,true：1, false:0。  
bytes<M>:Fixed size byte array, 0 < M <= 32, bytes is the alias for bytes1.
bytes:Dynamically allocate size byte arrays. Not a value type.  
String: Dynamic size UTF8 encoded string, not a value type.  
2. How to deploy a contract
Web3.js encapsulates the operation of the contract. When publishing a contract, you can use the new method of web3.cph.contract.
The main steps in the deployment process is that the callback of the new method will be executed twice, the first time the transaction of the contract is created, and the second time the deployment is completed at an address. It should be noted that the method can only be used after the deployment is completed, otherwise, the TypeError: javaContract.add is not a function will be reported.
