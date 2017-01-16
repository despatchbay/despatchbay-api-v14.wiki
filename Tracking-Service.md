http://api.despatchbay.com/soap/v14/tracking?wsdl

The Tracking Service returns tracking information for parcels (parcels are identified by tracking number)

## Methods

* [GetTracking](#gettracking)

### GetTracking

The `GetTracking` method returns tracking information for a parcel

````wsdl
<message name="GetTrackingRequest">
  <part name="trackingNumber" type="xsd:string"/>
</message>
<message name="GetTrackingResponse">
  <part name="return" type="tns:TrackingReturnType"/>
</message>

...

<operation name="GetTracking">
  <documentation>Returns tracking information for a tracking number</documentation>
  <input message="tns:GetTrackingRequest"/>
  <output message="tns:GetTrackingResponse"/>
</operation>
````

| Input                     | Output                                      |
| ------------------------- | ------------------------------------------- |
| (String) `TrackingNumber` | [`TrackingReturnType`](#trackingreturntype) |

## Types

* [TrackingCodeType](#trackingcodetype)
* [ArrayOfTrackingCodeType](#arrayoftrackingcodetype)
* [TrackingEventType](#trackingeventtype)
* [TrackingReturnType](#trackingreturntype)

### TrackingCodeType

The `TrackingCodeType` object represents a tracking event code. 

> **Tip:** A tracking event code is a category of event which may occur relating to a parcel such as "Delivered" or "Arrived at Hub". Tracking codes are unique per courier. The same type of tracking event may have one or more differing codes for each courier.

````wsdl
<xsd:complexType name="TrackingCodeType">
<xsd:all>
<xsd:element name="Code" type="xsd:int"/>
<xsd:element name="Description" type="xsd:string"/>
</xsd:all>
</xsd:complexType>
````

| Element Name  | Type     | Description
| ------------- | -------- | -----------
| `Code`        | Integer  | The tracking code
| `Description` | String   | Description of the tracking code

### ArrayOfTrackingCodeType

`ArrayOfTrackingCodeType` is an array of [`TrackingCodeType`](#trackingcodetype) objects

````wsdl
<xsd:complexType name="ArrayOfTrackingCodeType">
  <xsd:complexContent>
    <xsd:restriction base="SOAP-ENC:Array">
      <xsd:attribute ref="SOAP-ENC:arrayType" wsdl:arrayType="tns:TrackingCodeType[]"/>
    </xsd:restriction>
  </xsd:complexContent>
</xsd:complexType>
````

### TrackingEventType

````wsdl
<xsd:complexType name="TrackingEventType">
  <xsd:all>
    <xsd:element name="Date" type="xsd:string"/>
    <xsd:element name="Time" type="xsd:string"/>
    <xsd:element name="Code" type="xsd:string"/>
    <xsd:element name="Description" type="xsd:string"/>
    <xsd:element name="Location" type="xsd:string"/>
    <xsd:element name="Signatory" type="xsd:string"/>
  </xsd:all>
</xsd:complexType>
````

### ArrayOfTrackingEventType

````wsdl
<xsd:complexType name="ArrayOfTrackingEventType">
  <xsd:complexContent>
    <xsd:restriction base="SOAP-ENC:Array">
      <xsd:attribute ref="SOAP-ENC:arrayType" wsdl:arrayType="tns:TrackingType[]"/>
    </xsd:restriction>
  </xsd:complexContent>
</xsd:complexType>
````

### TrackingReturnType

````wsdl
<xsd:complexType name="TrackingReturnType">
  <xsd:all>
    <xsd:element name="CourierName" type="xsd:string"/>
    <xsd:element name="CourierID" type="xsd:int"/>
    <xsd:element name="ServiceName" type="xsd:string"/>
    <xsd:element name="ServiceID" type="xsd:int"/>
    <xsd:element name="TrackingType" type="xsd:string"/>
    <xsd:element name="TrackingHistory" type="tns:ArrayOfTrackingEventType"/>
  </xsd:all>
</xsd:complexType>
````