[38;5;11mUSAGE:[0m
    ThunderPipe [38;5;8m[OPTIONS][0m [38;5;14m<COMMAND>[0m

[38;5;11mEXAMPLES:[0m
    ThunderPipe [38;5;8mpublish my-mod.zip MyTeam risk-of-rain2 --token [0m
[38;5;8m$THUNDERSTORE_TOKEN[0m
    ThunderPipe [38;5;8mpublish my-mod.zip MyTeam lethal-company --token [0m
[38;5;8m$THUNDERSTORE_TOKEN --category moons --has-nsfw[0m
    ThunderPipe [38;5;8mvalidate package ./my-mod MyTeam --token $THUNDERSTORE_TOKEN[0m
    ThunderPipe [38;5;8mvalidate community risk-of-rain2[0m
    ThunderPipe [38;5;8mvalidate community lethal-company[0m

[38;5;11mOPTIONS:[0m
    -h, --help       Prints help information   
    -v, --version    Prints version information

[38;5;11mCOMMANDS:[0m
    [38;5;7mvalidate[0m                             Check that values and package files    
                                         meet Thunderstore's requirements       
    [38;5;7mcreate[0m                               Generate files required by Thunderstore
                                         packages                               
    [38;5;7mfetch[0m                                Retrieve information about packages    
                                         from Thunderstore                      
    [38;5;7mpublish[0m [38;5;7m<file>[0m [38;5;7m<team>[0m [38;5;7m<community>[0m    Upload a zipped package to Thunderstore
