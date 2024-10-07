If just good samaritans were enough to give you updated info, well took about hour to figure it out

Download Davinci
https://www.blackmagicdesign.com/support/family/davinci-resolve-and-fusion

if you are on a Tumbleweed newer system probably you will get the error missing 

`
Error: Missing or outdated system packages detected. Please install the following missing packages: libapr1 libapr-util1
`

Below the solution (it will warn you on discrepancies just go ahead)
https://software.opensuse.org/download/package?package=libapr1&project=home%3Afrispete%3ATumbleweed
For Tumbleweed

```
zypper addrepo https://download.opensuse.org/repositories/home:frispete:Tumbleweed/openSUSE_Tumbleweed/home:frispete:Tumbleweed.repo
zypper refresh
zypper install libapr1
```

and late you will still have extra error something as nonsensical as this 
`
errore /opt/resolve/bin/resolve: symbol lookup error: /lib64/libpango-1.0.so.0: undefined symbol: g_once_init_leave_pointer
`

Solution 
https://www.reddit.com/r/davinciresolve/comments/1d7cr2w/optresolvebinresolve_symbol_lookup_error/

```
cd /opt/resolve/libs
sudo mkdir disabled-libraries
sudo mv libglib* disabled-libraries
sudo mv libgio* disabled-libraries
sudo mv libgmodule* disabled-libraries
```