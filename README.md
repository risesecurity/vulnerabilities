# Vulnerabilities

- [CVE-2007-0430](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2007-0430)  
  The shared_region_map_file_np function in Apple Mac OS X 10.4.8 and earlier kernel allows local users to cause a denial of service (memory corruption) via a large mappingCount value.
- [CVE-2006-4178](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2006-4178)  
  Integer signedness error in the i386_set_ldt call in FreeBSD 5.5, and possibly earlier versions down to 5.2, allows local users to cause a denial of service (crash) via unspecified arguments that use negative signed integers to cause the bzero function to be called with a large length parameter, a different vulnerability than CVE-2006-4172.
- [CVE-2006-4172](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2006-4172)  
  Integer overflow vulnerability in the i386_set_ldt call in FreeBSD 5.5, and possibly earlier versions down to 5.2, allows local users to cause a denial of service (crash) and possibly execute arbitrary code via unspecified vectors, a different vulnerability than CVE-2006-4178.
- [CVE-2006-4655](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2006-4655)  
  Buffer overflow in the Strcmp function in the XKEYBOARD extension in X Window System X11R6.4 and earlier, as used in SCO UnixWare 7.1.3 and Sun Solaris 8 through 10, allows local users to gain privileges via a long _XKB_CHARSET environment variable value.

[^1]: Descriptions from [MITRE CVE List](https://www.cve.org/).
