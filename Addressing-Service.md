http://api.despatchbay.com/soap/v14/addressing?wsdl

> **Warning:** Usage of the Addressing Service is for genuine customers of Despatch Bay only. API usage is monitored and any usage of the Addressing Service which is not accompanied by genuine Shipping Service usage will be subject to account closure. If you would like to discuss your usage of the Addressing Service please [contact us](https://despatchbay.com/help-and-advice)

The Addressing Service allows you to search for UK addresses which can subsequently be fed into the [Shipping Service](../Shipping-Service) to create labels. Each address is uniquely identified by an `AddressKey`

> **Note**: The Addressing Service methods work only with UK addresses identified by Royal Mail postcodes. This includes The Isle of Man (IM postcodes), Channel Islands (JE & GY postcodes) and Northern Ireland (BT postcodes) but excludes the Republic of Ireland.

## Methods

* [FindAddress](#findaddress)
* [GetAddressByKey](#getaddressbykey)
* [GetAddressKeysByPostcode](#getaddresskeysbypostcode)

### FindAddress

The `FindAddress` method searches for a single address using a postcode and property number/name.

> **Note:** Searching using a property name can yield differing results. This method is best suited for use with addresses identified by a property number.

```wsdl
<message name="FindAddressRequest">
  <part name="postcode" type="xsd:string"/>
  <part name="property" type="xsd:string"/>
</message>
  <message name="FindAddressResponse">
  <part name="return" type="tns:AddressType"/>
</message>

...

<operation name="FindAddress">
  <documentation>
    Returns an address by searching on a given postcode/property combination
  </documentation>
  <input message="tns:FindAddressRequest"/>
  <output message="tns:FindAddressResponse"/>
</operation>
```

> **Tip:** If you simply want to find all possible addresses for a given postcode then use the [`GetAddressKeysByPostcode`](#getaddresskeysbypostcode) method.

| Input                                        | Output                        |
| -------------------------------------------- | ----------------------------- |
| (String) `postcode` <br> (String) `property` | [`AddressType`](#addresstype) |

### GetAddressByKey

The `GetAddressByKey` type returns an address matching a specified [`AddressKey`](#addresskeytype).

```wsdl
<message name="GetAddressByKeyRequest">
  <part name="key" type="xsd:string"/>
</message>
<message name="GetAddressByKeyResponse">
  <part name="return" type="tns:AddressType"/>
</message>

...

<operation name="GetAddressByKey">
  <documentation>
    Returns the address relating to a given [`AddressKey`](#addresskeytype) (as returned by [`GetAddressKeysByPostcode`](#getaddresskeysbypostcode))
  </documentation>
  <input message="tns:GetAddressByKeyRequest"/>
  <output message="tns:GetAddressByKeyResponse"/>
</operation>
```

| Input          | Output                        |
| -------------- | ----------------------------- |
| (String) `key` | [`AddressType`](#addresstype) |

### GetAddressKeysByPostcode

The `GetAddressyKeysByPostcode` method returns a list of address keys for a given postcode, each with a unstructured single-line string representation of the address. Each [`AddressKey`](#addresskeytype) can be subsequently fed into the [`GetAddressByKey`](#getaddressbykey) method in order to obtain a structured [`AddressType`](#addresstype) object.

```wsdl
<message name="GetAddressKeysByPostcodeRequest">
  <part name="postcode" type="xsd:string"/>
</message>
<message name="GetAddressKeysByPostcodeResponse">
  <part name="return" type="tns:ArrayOfAddressKeyType"/>
</message>

...

<operation name="GetAddressKeysByPostcode">
  <documentation>
    Returns all known addresses (with addressKeys) for a given postcode
  </documentation>
  <input message="tns:GetAddressKeysByPostcodeRequest"/>
  <output message="tns:GetAddressKeysByPostcodeResponse"/>
</operation>
```

| Input               | Output                                            |
| ------------------- | ------------------------------------------------- |
| (String) `postcode` | [`ArrayOfAddressKeyType`](#arrayofaddresskeytype) |

## Types

* [AddressType](#addresstype)
* [AddressKeyType](#addresskeytype)

### AddressKeyType
```wsdl
<xsd:complexType name="AccountType">
  <xsd:all>
    <xsd:element name="Key" type="xsd:string"/>
    <xsd:element name="Address" type="xsd:string"/>
  </xsd:all>
</xsd:complexType>
```

| Element Name | Type    | Description
| ------------ | ------- | -----------
| `Key`        | String  | Unique key identifying the address. For use with [`GetAddressByKey`](#getaddressbykey)
| `Address`    | String  | Single-line unstructured string representation of the address