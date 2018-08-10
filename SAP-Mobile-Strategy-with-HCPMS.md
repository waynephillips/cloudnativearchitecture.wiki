
## How does HCPms, SMP3 SDK, Kapsel, Gateway, PO, HCC fit together? 

So, the questions…

  * How to create a mobile app in context of SAP products and technologies? What is the architecture?
  * How to expose internal backend services to the Internet, in a secured and maintainable way?
  * How to manage security of the data on mobile device of a user?
  * How to enable and support features like offline capability, push notification etc. for a mobile app?
  * Do I need to maintain a separate user store for authentication purposes?
  * How to get the analytics/statistics of app usage. Factors like the number of users, device types, logs, audits etc.?
  * What is the meaning of buzzwords like Cordova, Kapsel, HCPms and HCC and how do they fit together?


**Problem statement** was to come out with a mobile app, which interacts with existing backend either ABAP based, or Java based (PO), which are not even on the Internet.

So how do I connect these two components together?

![](Image%208-10-18,%203-11%20PM.png)

The answer lies in bridging components with the SAP solutions/products 

![](Image%208-10-18,%203-12%20PM.png)
GREAT… but what are these SAP technologies/platforms?

So, lets bridge the gap with the components that will come together to weave a solution.

_So here we go!_

![](Image%208-10-18,%203-13%20PM.png)
Awesome!

So, now that we know what the ingredients are, let’s have a look at the recipe. To begin, let’s break down our task into smaller sub-tasks:

  * STEP 1: Exposing backend (ABAP/PO) in form of OData services
  * STEP 2: Take the backend (ABAP/PO) from Intranet (internal landscape) to internet (external) 
	* Take care of issues like firewall, security etc.
  * STEP 3: Develop a mobile app that 
	  * securely accesses on-premise backend services
	  * saves critical information on the device securely
	  * has offline capability
	  * has push facility
	  * can be developed using JavaScript.

_So let’s embark on our journey …_

**STEP 1**

To expose backend (ABAP/PO) services in form of OData, we may make use of:

  * NetWeaver Gateway for ABAP backend
  * Integration Gateway for PO backend. Another alternative could be a bespoke solution of using Apache Olingo/OData4j façade. ([The blog here](#)(/?p=105600) provides information on the bespoke solution)

This takes us a step closer to our understanding:

![](Image%208-10-18,%203-29%20PM.png)

**STEP 2**

Next, we need to expose our existing service to the Internet, without exposing the whole internal landscape. This is where HANA Cloud Connector comes into the picture. The Cloud Connector provides a light and easy way to establish secure connections from on-premise systems to SAP HANA Cloud Platform accounts (in our case HCPms, which is discussed next).

Following is the next refinement of our understanding

![](Image%208-10-18,%203-30%20PM.png)

The output of this step – a logical URL that maps to on-premise services, is configured within applications in HCPms, which are then accessed from mobile apps on device.

HCPms is an on-demand mobile solution hosted on SAP HANA Cloud. HCPms offers authentication, secure on-boarding, native push notifications, and reporting capabilities for enterprise mobile applications. It enables secure and seamless connectivity while on-the-go to on-premise systems hosted behind the internal firewall (or) on the Internet.

This brings us to following understanding:

![](Image%208-10-18,%203-30%20PM-1.png)

Let’s identify the last piece of the jigsaw. How to connect from device to HCPms for accessing the backend? This is where Kapsel SDK and Cordova come into the picture.

To understand, what Kapsel (SAP component) is, let’s first have a quick look at Cordova (open source standard).

Mobile apps are specific to a given device OS type for example apps that run on iOS is of *.ipa type, for android they are of *.apk type etc. These apps may be developed using Native SDKs, which would mean different development for same app on different device –

![](Image%208-10-18,%203-31%20PM.png)


To avoid having two different developments, and instead develop once deploy multiple times a HYBRID approach is used. This is done using Cordova.

The development is done using open standards like JavaScript, HTML5, and CSS3 – referred to as an HTML5 application. This application is wrapped using Cordova, which provides APIs to interact with devices and abstracts all device specific interaction –

![](Image%208-10-18,%203-31%20PM-1.png)

Cordova JS API provide JavaScript methods to access device features like

  * Camera,
  * Network Information etc.

Adding respective plugins to your Cordova project configures such capabilities.

SAP has created a similar plugin to:

  * Access local storage in a secured way (encryption enabled)
  * Logon, register and authenticate against the application created in HCPms/SMP
  * Provide offline capabilities
  * … several others

The plugin that provides these and many other features is called as Kapsel.

Kapsel is a set of plugins for Apache Cordova, which adds SMP capabilities to a Cordova application. Kapsel is a part of SMP3 SDK’s collection of libraries aimed at targeting hybrid development.

**Note:** SMP3 SDK provide other features for native development as well.

This brings us to the following understanding:

![](Image%208-10-18,%203-17%20PM.png)

For sure, there are alternate options to replace components for instance SMP (on-premise), HCI, API Management (APIGEE), Mocana (App Security), MDM (Mobile Secure) and corporate App Store (Mobile Place) etc.

**A word on authentication**

Although, not in scope of this blog, but let’s just have a flavour of the authentication capabilities of HCPms. HCPms subscriber can customize an identity provider (IdP) configuration with their own on-premise SAML 2.0 provider. Thus, eliminating a need of having a duplicate user store.

![](Image%208-10-18,%203-17%20PM-1.png)

This brings me to end of presenting a high level overview(my interpretation) of an end-to-end scenario for creating an app that consumes backend (on intranet), using SAP technologies. Hope it helps!


[reference](https://blogs.sap.com/2015/02/16/bird-s-eye-view-of-an-smphcpms-application-how-does-hcpms-smp3-sdk-kapsel-gateway-po-hcc-fit-together/ "Reference ")
