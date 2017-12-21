The Yarn and Flink web applications run on the EC2 master node, and the ports used are not open to the world. Therefore, to access this UI from your local web browser, you must proxy in there via an SSH tunnel:

1. Set up a Manual FoxyProxy configuration to redirect EC2 host URLs to port 8157 on localhost
    1. (Install [FoxyProxy Standard](https://getfoxyproxy.org/))
    1. Select **Add-ons...** from the **Tools** menu
    1. Click the **Extensions** tab on the left
    1. Click the **Preferences** button in the **FoxyProxy Standard** row
    1. Click the **Import** icon on the left
    1. Click the **Browse...** button below **Import Settings from FoxyProxy 6.x (current version)**
    1. Navigate to the `./flink-crawler/docs/emr-foxyproxy-firefox.json` file and click the **Open** button
1. (If the import doesn't work for you, here's how to configure these FoxyProxy settings yourself:)
    1. Click the **Add** icon on the left and set up the proxy as follows:
        1. Proxy Type: **SOCKS5**
        1. Send DNS through SOCKS5 proxy? **On**
        1. Title or Description: **EMR socks proxy**
        1. IP address, DNS name, server name: localhost
        1. Port: 8157
    1. Make sure **EMR socks proxy localhost** is turned **On**
    1. Make sure that **Use Enabled Proxies By Patterns and Priority** is selected in the pop-up menu
1. Once the **Master public DNS** appears (and the instances are provisioned and bootstrapped, which usually takes ~15 minutes, and the EMR console seems to require a complete page reload in order to display the current status properly), use that and your local copy of the scaleu-shared keypair file (which should be accessible only to its owner) to set up an SSH tunnel in a separate Terminal window:
    1. (chmod 0600 ~/Documents/AWS-ScaleUnlimited/id_rsa-scaleu-shared)
    1. ssh -i ~/Documents/AWS-ScaleUnlimited/id_rsa-scaleu-shared -N -D 8157 hadoop@ec2-nnn-nnn-nnn-nnn.compute-1.amazonaws.com
