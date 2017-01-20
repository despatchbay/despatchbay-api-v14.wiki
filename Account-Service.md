http://api.despatchbay.com/soap/v14/account?wsdl

The Account Service returns some basic information relating to your account. Currently you can use the Account Service to determine your account ID, name and available balance.

## Methods

* [GetAccount](#getaccount)
* [GetAccountBalance](#getaccountbalance)
* [GetSenderAddresses](#getsenderaddresses)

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

### GetSenderAddresses

The `GetSenderAddresses` method returns a list of sender addresses relating to the account.

```wsdl
<message name="GetSenderAddressesRequest"/>
<message name="GetSenderAddressesResponse">
  <part name="return" type="tns:ArrayOfSenderAddressType"/>
</message>

...

<operation name="GetSenderAddresses">
  <documentation>
    Returns your currently active collection / sender addresses
  </documentation>
  <input message="tns:GetSenderAddressesRequest"/>
  <output message="tns:GetSenderAddressesResponse"/>
</operation>
```

| Input     | Output                                                |
| --------- | ----------------------------------------------------- |
| none      | [ArrayOfSenderAddressType](#arrayofsenderaddresstype) |

## Types

* [AccountType](#accounttype)
* [AccountBalanceType](#accountbalancetype)
* [AddressType](#addresstype)
* [SenderAddressType](#senderaddresstype)
* [ArrayOfSenderAddressType](#arrayofsenderaddresstype)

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

### AddressType

The `AddressType` object represents a postal address. Addresses returned by [`GetSenderAddresses`](#getsenderaddresses) are always UK addresses ([ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) code `GB`)

```wsdl
<xsd:complexType name="AddressType">
  <xsd:all>
    <xsd:element name="CompanyName" type="xsd:string" minOccurs="0" maxOccurs="1"/>
    <xsd:element name="Street" type="xsd:string" minOccurs="1" maxOccurs="1"/>
    <xsd:element name="Locality" type="xsd:string" minOccurs="0" maxOccurs="1"/>
    <xsd:element name="TownCity" type="xsd:string" minOccurs="1" maxOccurs="1"/>
    <xsd:element name="County" type="xsd:string" minOccurs="0" maxOccurs="1"/>
    <xsd:element name="PostalCode" type="xsd:string" minOccurs="1" maxOccurs="1"/>
    <xsd:element name="CountryCode" type="xsd:string" minOccurs="1" maxOccurs="1"/>
  </xsd:all>
</xsd:complexType>
```

| Element Name     | Type   | Description
| ---------------- | ------ | -------------------------------
| `CompanyName`    | String | Company/Organisation name
| `Street`         | String | First line of street address
| `Locality`       | String | Second line of street address
| `TownCity`       | String | Town or city name
| `County`         | String | County
| `PostalCode`     | String | Postcode
| `CountryCode`    | String | [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) code. Always `GB` for addresses returned by [`GetSenderAddresses`](#getsenderaddresses)

### SenderAddressType
```wsdl
<xsd:complexType name="SenderAddressType">
  <xsd:all>
    <xsd:element name="SenderName" type="xsd:string" minOccurs="1" maxOccurs="1"/>
    <xsd:element name="SenderTelephone" type="xsd:string" minOccurs="1" maxOccurs="1"/>
    <xsd:element name="SenderEmail" type="xsd:string" minOccurs="1" maxOccurs="1"/>
    <xsd:element name="SenderAddress" type="tns:AddressType" minOccurs="1" maxOccurs="1"/>
    <xsd:element name="SenderAddressID" type="xsd:int" minOccurs="0" maxOccurs="1"/>
  </xsd:all>
</xsd:complexType>
```

| Element Name       | Type                        | Description
| ------------------ | --------------------------- | -----------
| `SenderName`       | String                      | Name of contact person
| `SenderTelephone`  | String                      | Telephone number of contact person 
| `SenderEmail`      | String                      | Email address of contact person
| `SenderAddress`    | [AddressType](#addresstype) | Object representing the address
| `SenderAddressID`  | Integer                     | The ID of this address

### ArrayOfSenderAddressType

`ArrayOfSenderAddressType` is an array of [`SenderAddressType`](#senderaddresstype) objects

```wsdl
<xsd:complexType name="ArrayOfSenderAddressType">
  <xsd:complexContent>
    <xsd:restriction base="SOAP-ENC:Array">
      <xsd:attribute ref="SOAP-ENC:arrayType" wsdl:arrayType="tns:SenderAddressType[]"/>
    </xsd:restriction>
  </xsd:complexContent>
</xsd:complexType>
```