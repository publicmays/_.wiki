McConnell, Steve. Software Estimation: Demystifying the Black Art. Microsoft Press, 2006.

### Designer's Security Checklist
* Education in place for team
* Someone on team signed up to monitor BugTraq and NTBugtraq
* Competitor's vulnerabilities analyzed to determine if the issues exist in this product
* Past vulnerabilities in previous versions of product analyzed for root cause
* Application attack surface is as small as possible
* If creating new user accounts, they are low privilege and have strong passwords
* Safe for scripting ActiveX controls thoroughly reviewed
* Sample code reviewed for security issues. You must treat sample code as production code
* Default install is secure
* Threat models complete for design phase
* Product has layered defenses
* Security failures logged for later analysis
* Privacy implicates understood and documented
* Plans in place to migrate appropriate code to managed code
* "End-of-life" plans in place for features that will eventually be deprecated
* Security response process in place
* Documentation reflects good security practice


### Developer's Security Checklist
* Code compiled with _-GS_ (if using Visual C++ .NET)
* Debug builds compiled with _-RTC1_ (if using Visual C++ .NET)
* Check all untrusted input is verified prior to being used or stored
* All buffer management functions are safe from buffer over-runs
* Review Strsafe.h for potential use in your code
* Review the latest update of dangerous or outlawed functions
* All DACLs well formed and "good" -- not _NULL_ or Everyone (Full Control)
* No harde-coded 14-character password fields (should be at least PWLEN + 1 for _NULL_, _PWLEN_ is defined in LMCons.h, and is 256)
* No references to any internal resources (server names, user names) in code