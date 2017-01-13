# Despatch Bay SOAP API v14 #

> This is a technical document. The information provided in this document is aimed at software developers who are familiar with SOAP web services.

To access and manage your Despatch Bay account using the Despatch Bay API, you build a client application that connects to one or more of the provided web services. While each service can be used independently, most real-world scenarios require that a client application uses multiple services.

The core messaging technology for the Despatch Bay API is [SOAP](https://en.wikipedia.org/wiki/SOAP), which is an XML- and HTTP-based protocol supported by most programming languages and frameworks. 

The web services are secured by means of [HTTP Basic Authentication](https://en.wikipedia.org/wiki/Basic_access_authentication). 

Since the Despatch Bay API is a collection of SOAP web services, there is nothing that you need to install in order to begin working with it. The only software necessary is SOAP client library for your chosen language or framework. For example, if you intend to write your client programs in Java, you will need to install Java and also a SOAP toolkit such as Axis. Many languages have built in support for consuming SOAP web services meaning that no additional libraries are necessary.

To use the Despatch Bay API, write a client program in a language of your choice. Develop your client program to send a request to one of the Despatch Bay Web Services, such as Addressing or Shipping. The relevant service will process the request and send back a response, which your client program will then process.

## Services

* [Account Service](Account-Service)
* [Addressing Service](Addressing-Service)
* [Shipping Service](Shipping-Service)
* [Tracking Service](Tracking-Service)