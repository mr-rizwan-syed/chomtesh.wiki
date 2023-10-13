## Horizontal Domain Recon
To gather Root / TLD using crt.sh
```
cd chomtesh
cp core/crt.sh .
chmod +x crt.sh
```
This will gather All subdomains and apex root domains associated to the target.

Here are some example commands:
```
./crt.sh <FolderOutput> <"Domain/OrganizationName">
```
```
./crt.sh teslaoutput tesla.com
./crt.sh teslaoutput "TESLA, INC."
```
![chomtesh_crtsh](https://i.imgur.com/lVpNY6L.png)
![chomtesh_org](https://i.imgur.com/E5CO0Y4.png)
![chomtesh_org](https://i.imgur.com/qJKZMOg.png)

## Dehashed API Dumper

What is Dehashed ?
DeHashed is a hacked-database search-engine created for Security Analysts, Journalists, Security Companies, and everyday people to help secure accounts and provide insight on database breaches and account leaks.

Standalone shell script to dump all data at once from dehashed API
Shell script to get maximum 10000 dumps of dehashed in one credit request
You need to purchase 'Enthusiast' package for 7 days which is the minimum subscription package.
```
cd chomtesh
cp core/dehashedapidumper.sh .
nano dehashedapidumper.sh
# Just change email & apikey value
```

![](https://i.imgur.com/PWrpJSE.png)

