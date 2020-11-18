**FAQ**

**What is a Viber business message?**

Viber business message is a transactional or promotional communication. It facilitates businesses to communicate with Viber users using the Viber platform.


**How does transactional and promotional messaging work?**

Depending on a message’s nature, it may be labelled as transactional or promotional. Transactional messages include pure text without any media and promotions. All other messages are promotional.

**What is a Viber Sender ID?**

The Viber sender ID identifies the brand and can be up to 25 characters long. It displays beside the brand’s logo.

**Can I have a Viber sender ID in languages other than English?**

Your sender ID can be in any language that’s supported by the Unicode standard.

**Can I include special characters in the Viber sender ID?**

Yes. Special characters are allowed in your sender ID.

**Can I have my brand’s logo alongside the sender ID?**

Yes. Your brand’s logo will appear beside the sender ID. You’ll need to submit five logos that’ll appear in different locations of the account. The dimensions of the logos are:
50 x 50
65 x 65
100 x 100
130 x 130
Viber supports only .png file format for the logo. Logo’s file size should not be more than 150 KB (each).

**Can I send messages to a Viber user who resides in a different geographical region?**

During onboarding, you’ll need to specify a list of countries-20 per sender ID-where you’d like your messages to go. Viber users whose registered mobile number doesn’t belong to these countries won’t receive your messages.

**What type of content can I send to a Viber user using Viber business messages?**

You can send a combination of plain text, an image, a button, and a document file. The message’s length can be up to 1,000 characters including special characters and spaces.
Viber emojis can also be sent in the message.

**What is the difference between one-way, two-way and session messages?**

The difference between the three modes of communication pertains to the ability of a Viber user to communicate back to the business. One-way messaging doesn’t include a reply option for the Viber user to send messages to the business whereas two-way and session can. Session messages are typically used for chatbot or contact center interactions.

**Do we have different commercials for one-way, two-way, and session messages?**

Yes. Commercials are based on monthly sender ID rental, per A2P message, and per session message delivered.

**Can I send a Viber message using an API?**

Yes. You can find the API documentation on https://vbm.rmlconnect.net

**Can I receive delivery reports? If yes, what details will be provided in the report?**

Yes, there is a separate API for delivery reports that provides the following indications for you to understand the status of the message. The statuses can indicate that the Viber user:

● is not a Viber user.

● has unsubscribed to block your business account.

● has subscribed to unblock your business account.

● has received the message.

● has received the message, but the message wasn’t delivered within a pre-defined time (TTL).

● has seen the message.

**What do you mean by time to live (TTL)?**

A message’s time to live determines the maximum amount of time Viber will try to deliver the message to the user. Every message can be assigned a TTL value that ranges from a minimum of 30 sec to a maximum of 1,209,600 sec (14 days). Viber attempts to deliver messages without a TTL value for up to 14 days. We recommend a minimum TTL value of 60 sec.

**What’s your server capacity?**

Our server capacity is 2,000 messages or queries per second (qps). If your customer’s campaign is exceptionally large, please inform us a few days before the campaign so we can appropriately increase the capacity.

**Is a two-way message and a session message the same?**

Not exactly. A Viber session message is an extension of the regular two-way message and is suited for businesses wanting to provide customer support. This feature is an appropriate communication channel for transactional/service traffic. Businesses would rather service clients through session messages then send promotional messages. The user initiates the session conversation that’s cheaper than a regular (one-way or two-way) message.

**How do you distinguish between a promotional and a transactional message?**

A promotional message will consist of:

● An advertisement of some sort

● An image

● A call-to-action button

● A document file
For example: commercial information about a sale or a discount.
If the message contains both text and image/button we will bill it as a promotional message.

A transactional message will be purely textual with more informative and personal content.
For example: information about an account balance, doctor’s appointment, package delivery schedule, etc.
In the API we define transactional traffic as pure text using message type, (message type 6, 106, 206, and 306).The rate card shows a lower price for transactional messages.

We recommend the first message between the business and its user be informative and personalized. Our experience shows that users react better to such messages rather than receiving a straight forward promotion.
For example: “Hi Snedden, we are happy to start talking on Viber...”

**Will credit be carried over to the next month?**

No. Opening credit will not be carried forward to the next month.

**What’s the minimum version of the Viber app that the user needs to install to receive Viber Business Messages?**

A user needs to install the following versions-or higher-to receive a Viber Business Message:

● Android: Viber version 5.4

● iOS: Viber version 5.3

**What are the supported file formats for document type of message?**

|Document Type|File format|Max file size|
|:------------|:----------|:------------|
|Document|.doc, docx, .rtf, .dot, .dotx, .odt ,odf, .fodt, .txt, .info|20MB|
|PDF|.doc, docx, .rtf, .dot, .dotx, .odt ,odf, .fodt, .txt, .info|20MB||
|Spreadsheet|.xls, xlsx, .ods, .fods, .csv, .xlsm, .xltx|20MB|






