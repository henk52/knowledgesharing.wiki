# Introduction

## References
* VIX
    * https://blogs.vmware.com/vix/2008/12/managing-vm-guests-using-vmrun.html
    * https://www.vmware.com/support/developer/vix-api/
    * https://www.vmware.com/support/developer/vix-api/vix115_reference/

Clone VM in vSphere: https://www.youtube.com/watch?v=Bu0XLOA07yU


* vmrun -T server -h IP_ADDR -u root -p ROOT_PW list
    * list all apps
* vmrun -T server -h IP_ADDR -u root -p ROOT_PW -gu GUEST_ROOT -gp GUEST_ROOT_PW runProgramInGuest "[DATASTORAGE] SOMETHING.vmx" /test_run.sh


fin
