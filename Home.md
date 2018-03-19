Welcome to the MonoSAR wiki. Built for the management and record keeping of Mono County's Search & Rescue Team.

- .Net Core 2.0
- EF Core
- MVC framework

- The Azure Keyvault configuration is purposefully not included in source control, and part of .gitignore . All sensitive connection information should be held in that vault. 

- Please only use DateTime.UtcNow as there's a difference between your local developer timezone, the azure production timezone, and whatever other magical Azure movements. 