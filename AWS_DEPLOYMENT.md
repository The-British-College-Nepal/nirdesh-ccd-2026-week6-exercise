# Week 6 AWS Elastic Beanstalk Deployment Evidence

Fill out every field below after deploying `ServiceCalc` to **AWS Elastic Beanstalk (.NET 8 on Amazon Linux 2023)** and terminating the environment.

- **Student Name:** Nirdesh Neupane
- **Student ID:** 77576131
- **AWS Region:** ap-southeast-2
- **Elastic Beanstalk URL:** http://wcf-calc-nirdesh-env.eba-udkm8m6m.ap-southeast-2.elasticbeanstalk.com
- **WSDL Endpoint Tested:** http://wcf-calc-nirdesh-env.eba-udkm8m6m.ap-southeast-2.elasticbeanstalk.com/Service1.svc?wsdl
- **Cleanup Confirmed (EB Environment Terminated):** Yes (environment `wcf-calc-nirdesh-env` terminated and application `wcf-calc-nirdesh` deleted)

## Reflection & Observations
1. In `ServiceCalc/Program.cs`, `app.UseDefaultFiles` (configured with `default.html`) and `app.UseStaticFiles()` serve `wwwroot/default.html` with `HTTP 200 OK` on `GET /`. Without a root page, requests to `/` would return `404 Not Found` because the CoreWCF SOAP service is hosted at `/Service1.svc`, causing Elastic Beanstalk health checks and browser root checks to report degraded/unhealthy status.
2. Output of `dotnet run --project ClientCalc` calling `http://wcf-calc-nirdesh-env.eba-udkm8m6m.ap-southeast-2.elasticbeanstalk.com/Service1.svc`:
   ```text
   Calling http://wcf-calc-nirdesh-env.eba-udkm8m6m.ap-southeast-2.elasticbeanstalk.com/Service1.svc ...
   Add(9, 2)      = 11
   Subtract(9, 2) = 7
   Multiply(9, 2) = 18
   Divide(9, 2)   = 4.5
   Power(9, 2)    = 81
   SquareRoot(9)   = 3
   ```
3. Developing with `.NET 8 + CoreWCF` is fully cross-platform: the same codebase builds, runs, and tests via the `dotnet` CLI on Windows, macOS, and Linux, and deploys to lightweight Linux PaaS hosts like Amazon Linux 2023 on Kestrel (with `Procfile` and forwarded headers). In contrast, legacy `.NET Framework 4.8` WCF services are tied to Windows, Visual Studio tooling, and IIS hosting, making cloud deployment heavier and more expensive.
4. During packaging on Windows PowerShell 5.1, `Compress-Archive` wrote subfolder paths using backslashes (`wwwroot\default.html`), which can fail to extract into a `wwwroot/` subdirectory on Amazon Linux 2023. Repackaging `servicecalc-eb.zip` with forward-slash entry paths (`wwwroot/default.html`) ensured Linux compatibility. Additionally, because the AWS account had no prior Elastic Beanstalk roles, creating `aws-elasticbeanstalk-ec2-role` (and its instance profile) and `aws-elasticbeanstalk-service-role` allowed the single-instance environment to launch cleanly.
5. Terminating Elastic Beanstalk environments immediately after testing stops ongoing compute, storage, and networking charges (preventing unexpected AWS bills or exhausting Free Tier/credit limits) and removes unused public endpoints to keep the AWS account clean and secure.
