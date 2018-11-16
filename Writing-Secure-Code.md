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
* Security support provider calls not hard-coded to NTLM (use Negotiate)
* Temporary file names are unpredictablee
* Calls to _CreateProcess_[AsUser] do not have _NULL_ as first argument if you know the full path name to the .EXE
* Unauthenticated connections cannot consume large resources
* Error messages do not give too much info to an attacker
* Highly privileged processes are scrutinized by more than one person--does the process require elevated privileges?
* Security sensitive code is commented appropriately
* No decisions made on the name of files
* Check that file requests are not for devices (i.e., COM1, PRN, etc.)
* No shared or writable PE segments
* No user data written to HKLM in the registry
* No user data written to c:\program files
* No resources opened for _GENERIC_ALL_, when lesser permissions will suffice
* Application allows binding to appropriate IP address, rather than 0 or _INADDR_ANY_
* Exported APIs with byte count vs. word count documented
* Impersonation function return values checked
* For every impersonation, there is a revert
* Service code does not create windows and is not marked interactive

###### Web and Database-Specific
* No Web page issues output based on unfiltered output
* No string concatenation for SQL statements
* No connections to SQL server as sa
* No ISAPI applications running in proces with IIS 5
* Force a codepage in all Web pages
* No use of _eval_ function with untrusted input in server pages
* No reliance on _REFERER_ header
* Any client-side access and validity checks are performed on the server also

###### RPC (Remote Procedure Call)
* IDL file(s) compiled with _/robust_
* _[range]_ used if appropriate
* RPC connections are authenticated
* Use of packet privacy and integrity investigated
* Strict context handles used
* Context handles != access checks
* _NULL_ context handles correctly handled
* Access is determined by security callbacks
* Implications of multiple RPC servers in a single process investigated

###### ActiveX, COM, and DCOM
* All ActiveX controls, marked as safe for scripting, are indeed safe
* _SiteLock_ use investigated

###### Crypto and Secret Management
* No embedded secret data (EXE, DLL, registry, files, etc.)
* Secret data is secured appropriately
* Calls to _memset/ZeroMemory_ on private data are not optimized away. If they are, replace with _SecureZeroMemory_
* No home-developed crypto code--use CryptoAPI or _System.Security.Cryptography_
* Rnaomd number generation reviewed
* Password generation is random
* RC4 code does not reuse an encryption key
* RC4-encrypted data has integrity checking
* No weak crypto (128-bit vs. 40-bit)

###### Managed Code
* FXCop has no security complaints
* No sensitive data in XML or configuration files
* Classes are marked _final_, if appropriate
* Inheritance demands on classes, if appropriate
* All assemblies are strong-named
* Assemblies use _RequireMinimum_ to define the must-have grant set
* Assemblies use _RequestRefuse_ to reject specific permissions
* Assemblies use _RequestOptional_ to outline optional permissions that may be required
* Assemblies that allow partial trust are thoroughly reviewed and have a valid partial-trust scenario
* Demand appropriate permissions
* _Assert_ is followed by _RevertAssert_ to keep time of asserted permission small
* Code that denies access based on a filename is carefully checked
* _Assert_ trumps calls to _PermitOnly_ and _Deny_ further up the stack
* Check code that attempts to operate otherwise
* _LinkDemand_ thoroughly audited for correctness. Are link demands really required?
* No stack trace provided to untrusted users
* _SuppressUnmanagedCodeSecurityAttribute_ used with caution
* Managed wrappers to unmanaged code checked for correctness

### Tester's Security Checklist
* List of attack points derived from threat model decomposition process
* Comprehensive data mutation tests in place
* Comprehensive SQL and XSS tests in place
* Application tested with _Safe_DllSearchMode_ registry setting set to 2 on Windows XP or tested on the default install of Microsoft Windows .NET Server 2003
* Competitor's vulnerabilities analyzed to determine whether the issues exist in this product
* Past vulnerabilities in previous versions of product analyzed for root cause
* If the application is not an administrative tool, test that it runs correctly when user has no administrative rights
* If the application is an administrative tool, test that it fails gracefully and early if the user is not an admin
* Application attack surface is as small as possible
* Default install is as secure as possible
* Tested all Safe-for-scripting ActiveX controls methods, properties, and events to verify that all such interfaces are indeed safe to call from script
* Sample code tested for security issues