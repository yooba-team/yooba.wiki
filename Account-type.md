Yooba is for shopping and for business. According to its application scenario, Yooba has
4 types of accounts: Account,Private Account, Store, Contract. 

## Account
Account is a basic type of account for Yooba. Most consumer account types are
Accounts. Account can perform normal transactions, create smart contracts, vote,
upload goods/services, downline goods/services, buy/sell goods/services. From the
Account structure above, you can see that in addition to the balance attribute, Account
in Yooba also introduces homepage, score, goodsroot, historyurl, and ordersurl. Give
a brief introduction below.

## Store
Like basic Account type.Store can contain Store and Account inside.

## Private Account 

Private Account is use for who every care about the the privacy.User can use private account to buy/send a transaction privately. Yooba use zk-SNARKS for this.

## Contract 

Contract is a smart contract. Smart contracts are a collection of codes that accomplish
a specific function. It can run on each node's virtual machine. Since the language for 
YOOBA white paper (v1.3)
writing Contract is Turing complete, Contract can implement a very large number of
unique applications and functions, as long as the imagination is rich enough. At
Ethereum, Contract is widely used in the issuance of tokens. Of course, the smart
contract in Yooba is not mainly used for this, it can be used as a pre-condition or postcondition
of the transaction to ensure the smooth progress of the transaction. It can
also be bought and sold in the form of goods as a carrier for a wide range of virtual
products such as coins, limited-time products (image products, knowledge products),
insurance, instant services, and so on. 