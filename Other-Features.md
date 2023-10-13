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

