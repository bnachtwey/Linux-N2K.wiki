[further readings](https://wiki.debian.org/SecureBoot#MOK_-_Machine_Owner_Key)
## Basic Commands
The _Machine Owner Keys_ are managed with the `mokutil`:

<code> mokutil <OPTIONS> [ARGS...]</code>

with
| Option | Meanig |
| ------ | ------ |
| `--list-enrolled` | List the enrolled keys |
| `--list-new` | List the keys to be enrolled |
| `--list-delete` | List the keys to be deleted |
| `--import <der file...>` | Import given key | 
| `--delete <der file...>` | Delete specific keys, as given after `--export` |
| `--revoke-import` | Revoke the import request |
| `--revoke-delete` | Revoke the delete request |
| `--export` | Export keys to files |
| `--password` | Set MOK password |
| `--reset` | Reset MOK list, needed to clean up list |
| `--root-pw` | Use the root password |

## Create new MOK for signing
    openssl req -new -x509 -newkey rsa:2048 -keyout MOK.priv -outform DER -out MOK.der -days 36500 -subj "/CN=My Name/" -nodes

e.g. (I strongly suggest to use absolute paths for the key)

    mkdir /root/mokkeys
    cd /root/mokkeys
    openssl req -new -x509 -newkey rsa:2048 -keyout MOK.priv -outform DER -out MOK.der -days 36500 -subj "/CN=My Server/" -nodes

## Import new key
    mokutil --import /root/mokkeys/MOK.der

## Check keys
    ~# mokutil --list-enrolled | grep -A 8 -B 1 SHA1
    [key 1]
    SHA1 Fingerprint: 53:61:0c:f8:1f:bd:7e:0c:eb:67:91:3c:9e:f3:e7:94:a9:63:3e:cb
    Certificate:
        Data:
            Version: 3 (0x2)
            Serial Number:
                ed:54:a1:d5:af:87:48:94:8d:9f:89:32:ee:9c:7c:34
            Signature Algorithm: sha256WithRSAEncryption
            Issuer: CN=Debian Secure Boot CA
            Validity
The new is not enrolled, this needs a _reboot_ of your server, until then it's _to be enrolled_:

    ~# mokutil --list-new | grep -A 8 -B 1 SHA1
    [key 1]
    SHA1 Fingerprint: 09:bc:59:bf:64:e8:d3:66:2c:22:a7:87:23:51:71:c1:af:53:d9:e4
    Certificate:
        Data:
            Version: 3 (0x2)
            Serial Number:
                2f:2e:36:6e:c9:95:e0:e9:2e:ab:a0:c6:c3:4b:a5:59:ad:4d:f2:9e
            Signature Algorithm: sha256WithRSAEncryption
            Issuer: CN=My Server
            Validity