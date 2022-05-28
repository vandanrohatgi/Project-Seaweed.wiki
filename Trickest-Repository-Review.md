This wiki goes into the details of the available information, tools and Ideas from the [Trickest Repository](https://github.com/trickest/cve) that can be used for the project Seaweed.

### CVE Updates

Trickest collects new CVE data from an awesome github repository known as  [CVE list repository](https://github.com/CVEProject/cvelist). We can also use it to fetch CVE data because they present it in a nice easy to parse JSON. Example:

```
{
    "data_type": "CVE",
    "data_format": "MITRE",
    "data_version": "4.0",
    "CVE_data_meta": {
        "ASSIGNER": "secure@microsoft.com",
        "ID": "CVE-2022-22006",
        "STATE": "PUBLIC"
    },
...
```
### Collecting POCs

Next, They collect the references from the CVE data which hold URLs for POCs. On top of that Trickest uses find-gh-repo to collect POCs hosted on github and adds their URL to the repo. We can extract these POC URLs straight from Trickest instead of CVE list (It contains lesser number of POCs, lesser the number of POCs; lesser are the chances of of us testing for a CVE) for further processing.

Trickest provides an [atom feed](https://github.com/trickest/cve/commits/main.atom). It provides updates that were made to the trickest repo (intended for it to notify you if any specific vendor gets a CVE). which we can try and use to trigger our automation.