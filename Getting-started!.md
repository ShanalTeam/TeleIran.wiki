# Create Developer Account

To begin working around the TeleTurk you will need a [Developer account](https://my.telegram.org/) from Telegram's official website.
After you create the developer account and saving the data requested there, you will get an App **api_id** and an App **api_hash** we will use these later.

# Configuration

TeleTurk has a [Configuration](https://github.com/ShanalTeam/TeleTurk/blob/master/TeleTurk.Core/Configuration.cs) file that needs to be fill before setting up the core. So you need to change variables with your own data to getting it started!

## _apiId_

Here you should set your own api id that you have got from Developer Account. it is an integer number.

## _apiHash_

your own Api hash that developer account gives to you. this is a string type.

## _phoneNumber_

Your own phone number that will be use to register in telegram and sing in.

## _currentLayer_

Do not change this variable unless you know how to update Schema!

## _LangCode_

Language code that our client will use for now we only support "en" as English.




