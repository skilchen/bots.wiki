## Configuration Overview

Out of the box bots does nothing. You have to configure bots for your
specific edi requirements.  
Check out different ways to [start your own configuration](ConfigurationHow).  
See [debug overview](Debug) for info how to debug while making a
configuration.  
Bots also has nice features for [configuration change management](DeploymentEnv) 
(build test sets for you configuration, easier pushing of changes from test to 
production).



### Configuration explained in short

-   'routes' are edi-workflows.
-   'channels' do the communication (from file system, ftp, etc).
-   each route hs an 'inchannel' and an 'outchannel'
-   Translations rules determine: translate what to what.



### Most asked configuration topics

-	[composite routes](RoutesComposite)
-	[passthrough route](RoutesPass) (without translation)
-	[options for outgoing filenames](Filenames)
-	[direct database communication](ChannelsDatabase)
-	[partner specific translations](TranslationperPartner)
-	[code conversion](MappingCcode)
-	view [business documents](ConfigurationBotskey) instead of edi-files.
-	[confirmations/acknowledgements](Confirmations)
-	[merging and enveloping outgoing edi files](ConfigurationMerge)
-	[partner specific syntax](GrammarsPartnerSyntax) (especially for x12
	and edifact)

