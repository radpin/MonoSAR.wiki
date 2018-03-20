### Welcome to the MonoSAR wiki! 

Built for the management and record keeping of Mono County's Search & Rescue Team.

- .Net Core 2.0
- EF Core
- MVC framework

- The Azure Keyvault configuration is purposefully not included in source control, and part of .gitignore . All sensitive connection information should be held in that vault. 

### Development Conventions

- Please only use DateTime.UtcNow as there's a difference between your local developer timezone, the azure production timezone, and whatever other magical Azure movements. 

- For creation of [data transfer objects (view model, pocos, etc) ](https://en.wikipedia.org/wiki/Data_transfer_object) , please place the creation of those into the model's constructor. Please do not place it in the controller or (aghast!) data model. An example is [Models.Membership.MemberSummaryItem](https://github.com/radpin/MonoSAR/blob/master/MonoSAR/Models/Membership/MemberSummaryItem.cs).