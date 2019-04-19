To install a RACE-Masternode on your own VPS simply to the following steps
1.) Open a SSH-Session to your VPS as root (e.g. on VULTR, DigitalOcean, ...)
    (for example you can use PuTTy or BitVise to open a SSH-Session)
2.) type in the follwing line (copy/paste)
    > bash <(curl <TOBEDONE>)
3.) be patient and wait (minimum 60 minutes)
4.) copy the blue line of the output (something like the following)
    > RACEMNxx <IP>:8800 <key> tx id
    (NOTE: you can bring it to clipboard in PuTTy or Bitvise by marking the line and click once with the right mouse-button)
5.) paste the line to masternode.conf on your Windows-Wallet
6.) start / restart your Wallet on windows
7.) start the masternode from Windows
8.) DONE
