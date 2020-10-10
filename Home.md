# Maltego Integration
# Clearbit
## Supported API Endpoints

All Clearbit API endpoints are supported that integrate with [Maltego] entities and includes the following:

1. [Risk](https://clearbit.com/docs#risk-api)
1. [Name to Domain](https://clearbit.com/docs#name-to-domain-api)
1. [Autocomplete](https://clearbit.com/docs#autocomplete-api)
1. [Logo](https://clearbit.com/docs#logo-api) with the `size` parameter set at `48` and the `format` parameter as `png`

The [`API-Version` Request Header](https://clearbit.com/docs#versioning) is never sent.

# Maltego
## Installation

The **Maltego Transform Hub is the preferred installation method** for end users with Maltego clients from [v3.6 "Chlorine" release](http://maltego.blogspot.com.au/2015/02/calling-all-transform-writers-and.html) and onwards, i.e. v4.1 "m4", "CE" (Community Edition), "Classic" and "XL".

End users with Maltego clients prior to the [v3.6 "Chlorine" release](http://maltego.blogspot.com.au/2015/02/calling-all-transform-writers-and.html), i.e. v3.3 "Radium", v3.4 "Tungsten" and v.3.5 "Carbon" are **no longer supported** due to the rotation of the X.509 Certificate in these versions [of the Maltego clients].
 
### Maltego Transform Hub
The @Clearbit Maltego integration can be installed with the Maltego Transform Hub by dragging the mouse over and then clicking the _"Install"_ button as per the following screenshot of the Maltego Client User Interface (UI):

![m4 Transform Hub](https://github.com/cmlh/Maltego-Clearbit/raw/gh-pages/images/Transform_Hub.png)

#### Maltego Transform Setting

##### ClearbitAPI Key

A @Clearbit API Key can be obtained from their [Dashboard](https://dashboard.clearbit.com/signup).

An API Key is required for both the [Risk API](https://clearbit.com/docs#risk-api) and [Name to Domain API](https://clearbit.com/docs#name-to-domain-api).

Pricing for more than <50K requests to their Risk API is available on their [web site](https://clearbit.com/pricing).

###### Upon Installation

The @Clearbit API Key is then entered into respective field of the Maltego "_Clearbit_" dialog box:

![m4 Transform Setting](https://raw.githubusercontent.com/cmlh/Maltego-Clearbit/gh-pages/images/Transform_Setting-API_Key.PNG)

###### Replace @Clearbit API Key

1. Click _Details_ on _Home_->_Transform Hub_->_Clearbit_

![Transform Hub](https://github.com/cmlh/Maltego-Clearbit/raw/gh-pages/images/Transform_Hub-Installed-Details.PNG)

1. Click _Settings_

![Transform Hub](https://github.com/cmlh/Maltego-Clearbit/raw/gh-pages/images/Transform_Seed_Details.png)

1. Enter the replacement @Clearbit API Key into the _Transform Seed Settings_

![Transform Seed Settings](https://github.com/cmlh/Maltego-Clearbit/blob/gh-pages/images/Transform_Seed_Setting.PNG)
