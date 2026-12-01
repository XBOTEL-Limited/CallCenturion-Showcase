# CallCenturion

CallCenturion is an AI call screening and virtual receptionist platform for
consumers and small businesses. It asks callers why they are calling and can
transfer the call or take a message based on the configured call flow.

## My role

I designed and built CallCenturion as founder of XBOTEL. My work spans the
Python backend on AWS, telephony and AI integration, and the C#/.NET MAUI
mobile app.

## How it works

OpenSIPS and FreeSWITCH handle telephony signalling and call routing.
An AI voice agent screens callers and captures their intent. The Python
backend uses AWS Lambda, API Gateway and Aurora MySQL to support the service.
The mobile app gives users access to CallCenturion from their phones.

## Engineering decision

For outbound calling, I used the phone's native dialler and a call bridge.
This lets users place calls from their mobile while presenting their
CallCenturion number to the recipient.

[Visit CallCenturion](https://www.callcenturion.com)
