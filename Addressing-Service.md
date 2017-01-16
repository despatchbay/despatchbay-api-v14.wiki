http://api.despatchbay.com/soap/v14/addressing?wsdl

> **Warning:** Usage of the Addressing Service is for genuine customers of Despatch Bay only. API usage is monitored and any usage of the Addressing Service which is not accompanied by genuine Shipping Service usage will be subject to account closure. If you would like to discuss your usage of the Addressing Service please [contact us](https://despatchbay.com/help-and-advice)

The Addressing Service allows you to accurately lookup UK addresses which can subsequently be fed into the [Shipping Service](../Shipping-Service) to create labels. Each address is uniquely identified by an `AddressKey`

## Methods

* [FindAddress](#findaddress)
* [GetAddressByKey](#getaddressbykey)
* [GetAddressKeysByPostcode](#getaddresskeysbypostcode)

### FindAddress

The `FindAddress` method searches for a single address using a postcode and property number/name.

> **Note:** Searching using a property name can yield differing results. This method is best suited for use with properties identified by a number.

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

| Input                                    | Output                      |
| ---------------------------------------- | --------------------------- |
| (String) postcode <br> (String) property | [AddressType](#addresstype) |

