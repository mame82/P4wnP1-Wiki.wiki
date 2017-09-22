# Module Development

### The Architecture
If you want to develop custom payloads, you have to understand how P4wnP1 includes files and invokes functions.
When the P4wnP1 boots, the P4wnP1.service is run which invokes the file `boot/boot_P4wnP1`  
It it reads the `setup.cfg` and the payload in `payload/$PAYLOAD` which overrides variables defined in `setup.cfg`. Since this happens at the start, any functionality thats outside the callbacks (seen below) is executed immediately!
When P4wnP1 configures the different gadgets, it looks at the variables defined earlier by the setup.cfg and the selected payload.  
When running through this routine, P4wnP1 uses `declare -f <callback function> > /dev/null && <callback function>` to determine if `callback function` is defined and executes it when it is.  
Available callbacks are (listed by their usual sequence of execution:
1. onNetworkUp (gets called when the target connected to the interface)
2. onTargetGotIP (gets called when the target got an IP-address assigned by the P4wnP1)
3. onKeyboardUp (gets called when the target finished installing the driver)
4. onLogin (gets called when somebody ssh's into P4wnP1)  

**Note:** This order isn't guaranteed since some functions are run asynchronously.  
`payload/template.txt` is a good place to start and it contains some further documentation.
