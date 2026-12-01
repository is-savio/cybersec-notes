users and groups
-- each account has a numeric user id the UID.
id and group commands can be used to get the numeric id and the gorups u belong to.
-each account has a main primary group and many supplementary gorups.
-sudo command consults the configured policy for permissions to use the requested tagret identity(by default the root user).

login and non login shell
-difference is the startup config ie the files the shell reads when it opens 
-for login shell it reads the profile files for setting up env variables and so whereas non loign shelss skips those,