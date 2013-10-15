# Openwsman Command-Line Client

[wsmancli](https://github.com/Openwsman/wsmancli) is the command line
client which uses the openwsman client interface and API to provide a
utility for testing and accessing WS-Management information from the
command line.

## RPM package

Most RPM-based Linux distributions ship the <tt>wsmancli</tt> package.
You can also get the latest version at the [open build
service](https://build.opensuse.org/package/show/Openwsman/wsmancli)

## Usage

    wsman [Option...] <action> <Resource Uri>

### Help Options

<table>
<tr><td>-?, --help</td><td></td></tr>
<tr><td>--help-all</td><td>Show help options</td></tr>
<tr><td>--help-enumeration</td><td>Enumeration Options</td></tr>
<tr><td>--help-tests</td><td>Test Cases</td></tr>
<tr><td>--help-cim</td><td>CIM Options</td></tr>
<tr><td>--help-flags</td><td>Request Flags</td></tr>
<tr><td>--help-event</td><td>Subscription Options</td></tr>
</table>

### Application Options

<table>
<tr><td>-q, --version</td><td></td><td>Display application version</td></tr>
<tr><td>-d, --debug=1-6</td><td>Set the verbosity of debugging output.</td></tr>
<tr><td>-j, --encoding</td><td>Set request message encoding</td></tr>
<tr><td>-c, --cacert=&lt;filename&gt;</td><td>Certificate file to verify the peer</td></tr>
<tr><td>-A, --cert=&lt;filename&gt;</td><td>Certificate file. The certificate must be in PEM format.</td></tr>
<tr><td>-K, --sslkey=&lt;key&gt;</td><td>SSL Key.</td></tr>
<tr><td>-u, --username=&lt;username&gt;</td><td>User name</td></tr>
<tr><td>-g, --path=&lt;path&gt;</td><td>Service Path (default: 'wsman')</td></tr>
<tr><td>-J, --input=&lt;filename&gt;</td><td>File with resource for Create and Put operations in XML, can be a SOAP envelope</td></tr>
<tr><td>-p, --password=&lt;password&gt;</td><td>User Password</td></tr>
<tr><td>-h, --hostname=&lt;hostname&gt;</td><td>Host name</td></tr>
<tr><td>-b, --endpoint=&lt;url&gt;</td><td>End point</td></tr>
<tr><td>-P, --port=&lt;port&gt;</td><td>Server Port</td></tr>
<tr><td>-X, --proxy=&lt;proxy&gt;</td><td>Proxy name</td></tr>
<tr><td>-Y, --proxyauth=&lt;proxyauth&gt;</td><td>Proxy user:pwd</td></tr>
<tr><td>-y, --auth=&lt;basic|digest|gss&gt;</td><td>Authentication Method</td></tr>
<tr><td>-a, --method=&lt;custom method&gt;</td><td>Method (Works only with 'invoke')</td></tr>
<tr><td>-k, --prop=&lt;key=val&gt;</td><td>Properties with key value pairs (For 'put', 'invoke' and 'create')</td></tr>
<tr><td>-C, --config-file=&lt;file&gt;</td><td>Alternate configuration file</td></tr>
<tr><td>-O, --out-file=&lt;file&gt;</td><td>Write output to file</td></tr>
<tr><td>-V, --noverifypeer</td><td>Not to verify peer certificate</td></tr>
<tr><td>-v, --noverifyhost</td><td>Not to verify hostname</td></tr>
<tr><td>-I, --transport-timeout=&lt;time in sec&gt;</td><td>Transport timeout in seconds</td></tr>
</table>

### Identify

Using <tt>wsman identify</tt> is the simplest way to ensure correct client-server communication.

Run it as

    wsman identify -h <hostname> -P <port> -u <user> -p <pass>

    wsman identify -h localhost -P 5985 -u wsman -p secret

### Enumerate

Enumeration requires a [[resource path]] to address the correct CIM
class

    wsman enumerate -h localhost -P 5985 -u wsman -p secret http://sblim.sf.net/wbem/wscim/1/cim-schema/2/Linux_ComputerSystem

This call will return an XML representation of the matching resoure(s).


## WSMAN - Windows / Linux Command Conversion

[WSMAN - Windows / Linux Command Conversion](http://en.community.dell.com/techcenter/systems-management/w/wiki/4375.wsman-windows-linux-command-conversion.aspx)

## Further links

[Dell](http://www.dell.com) has put together a document about
[Programmatic scripting with
WSMAN](http://en.community.dell.com/techcenter/extras/m/white_papers/20097326/download.aspx&ei=d7xbUriGDM2k0AW8zYHgCQ&usg=AFQjCNF28G78x1dFIwk66YMVvaeWQSCA8w&sig2=KCDsb1XWOgbe1KSgxb1Z7A)
