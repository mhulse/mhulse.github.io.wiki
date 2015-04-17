## Introduction

<img width="100%" src="https://cloud.githubusercontent.com/assets/218624/7205867/39a346f8-e4e1-11e4-86ed-cef541d16598.gif" alt="Ugh, Windows.">

**Uuuuuggggh, Windows** :cry:

… Now that **THAT’s** out of the way …

## Setup

1. On Windows, open application “Server Manager”.
1. Open Web Platform Installer and searched `URL ReWrite 2.0`, make sure
it’s installed.
1. At the root level of your WordPress installation, next to your `.htaccess`, open or create a file named `Web.config` and add this:

 ```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
	<system.webServer>
		<rewrite>
			<rules>
				<rule name="wordpress" patternSyntax="Wildcard">
					<match url="*" />
					<conditions>
						<add input="{REQUEST_FILENAME}" matchType="IsFile" negate="true" />
						<add input="{REQUEST_FILENAME}" matchType="IsDirectory" negate="true" />
					</conditions>
					<action type="Rewrite" url="index.php" />
				</rule>
			</rules>
		</rewrite>
	</system.webServer>
</configuration>
```

1. Save `Web.config` and push to your server.

Done!

### Links:

* [WordPress › Support » Installation: "pretty" permalinks](https://wordpress.org/support/topic/pretty-permalinks-4#post-1302603)
* [Microsoft IIS: Enabling Pretty Permalinks in WordPress](http://www.iis.net/learn/extensions/url-rewrite-module/enabling-pretty-permalinks-in-wordpress)
* [Microsoft IIS: Using the URL Rewrite Module](http://www.iis.net/learn/extensions/url-rewrite-module/using-the-url-rewrite-module)