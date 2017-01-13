http://api.despatchbay.com/soap/v14/account?wsdl

The Account Service returns some basic information relating to your account. Currently you can use the Account Service to determine your account ID, name and available balance.

## Methods

* [GetAccount](#getaccount)
* [GetAccountBalance](#getaccountbalance)

### GetAccount

The `GetAccount` method returns account information, including the account balance, for the currently authenticated account.

```wsdl
<message name="GetAccountRequest"/>
<message name="GetAccountResponse">
  <part name="return" type="tns:AccountType"/>
</message>

...

<operation name="GetAccount">
  <documentation>Returns your account information</documentation>
  <input message="tns:GetAccountRequest"/>
  <output message="tns:GetAccountResponse"/>
</operation>
```

| Input     | Output                      |
| --------- | --------------------------- |
| none      | [AccountType](#accounttype) |

### GetAccountBalance

The `GetAccountBalance` method returns the account balance for the currently authenticated account.

```wsdl
<message name="GetAccountBalanceRequest"/>
<message name="GetAccountBalanceResponse">
  <part name="return" type="tns:AccountBalanceType"/>
</message>

...

<operation name="GetAccountBalance">
  <documentation>
    Returns your current account balance and available balance
  </documentation>
  <input message="tns:GetAccountBalanceRequest"/>
  <output message="tns:GetAccountBalanceResponse"/>
</operation>
```

| Input     | Output                                    |
| --------- | ----------------------------------------- |
| none      | [AccountBalanceType](#accountbalancetype) |

## Types

* [AccountType](#accounttype)
* [AccountBalanceType](#accountbalancetype)

### AccountType
```wsdl
<xsd:complexType name="AccountType">
  <xsd:all>
    <xsd:element name="AccountID" type="xsd:int"/>
    <xsd:element name="AccountName" type="xsd:string"/>
    <xsd:element name="AccountBalance" type="tns:AccountBalanceType"/>
  </xsd:all>
</xsd:complexType>
```

| Element Name     | Type                                       | Description
| ---------------- | ------------------------------------------ | -----------
| `AccountID`      | Integer                                    | The Despatch Bay account ID
| `AccountName`    | String                                     | The account name
| `AccountBalance` | [AccountBalanceType](#accountbalancetype)  | An object representing the current balance of the account

### AccountBalanceType
```wsdl
<xsd:complexType name="AccountBalanceType">
  <xsd:all>
    <xsd:element name="Balance" type="xsd:float"/>
    <xsd:element name="AvailableBalance" type="xsd:float"/>
  </xsd:all>
</xsd:complexType>
```

| Element Name       | Type                | Description
| ------------------ | ------------------- | -----------
| `Balance`          | Float               | The current balance of credits on the account
| `AvailableBalance` | Float               | The current available balance (taking into account any overdraft limit)