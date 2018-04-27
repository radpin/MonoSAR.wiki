### Welcome to the MonoSAR wiki! 

Built for the management and record keeping of Mono County's Search & Rescue Team.

- .Net Core 2.0
- EF Core
- MVC framework

- The Azure Keyvault configuration is purposefully not included in source control, and part of .gitignore . All sensitive connection information should be held in that vault. 

### Care & Feeding of the Content

- Use the [Azure Storage Explorer](https://azure.microsoft.com/en-us/features/storage-explorer/) to add/modify/delete documents (pdfs, excel, etc). 


### Development Conventions

- Please only use DateTime.UtcNow as there's a difference between your local developer timezone, the azure production timezone, and whatever other magical Azure movements. 

- For creation of [data transfer objects (view model, pocos, etc) ](https://en.wikipedia.org/wiki/Data_transfer_object) , please place the creation of those into the model's constructor. Please do not place it in the controller or (aghast!) data model. An example is [Models.Membership.MemberSummaryItem](https://github.com/radpin/MonoSAR/blob/master/MonoSAR/Models/Membership/MemberSummaryItem.cs).

- Regarding the object model, models for mvc, ef models, and dto's: looking at members, [Models.DB.Member](https://github.com/radpin/MonoSAR/blob/master/MonoSAR/Models/DB/Member.cs) is the EF class. It can be transformed into the [MemberSummaryItem](https://github.com/radpin/MonoSAR/blob/master/MonoSAR/Models/Membership/MemberSummaryItem.cs) which is designed for MVC binding and has a lot of properties. Leaner and meaner is the [MemberStubItem](https://github.com/radpin/MonoSAR/blob/master/MonoSAR/Models/Membership/MemberStubItem.cs), which is for drop down binding and has a person's name and their ID. 

### Third Party Integrations

This currently uses [Twilio](https://www.twilio.com/) for phone/sms, and [SendGrid](https://app.sendgrid.com/) for email.
