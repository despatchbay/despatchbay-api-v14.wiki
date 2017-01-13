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

