This wiki goes into the details of the available information, tools and Ideas from the [Trickest Repository](https://github.com/trickest/cve) and / or other sources that can be used for the project Seaweed.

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

[The Nuclei project](https://github.com/projectdiscovery/nuclei) holds a lot of value for our use case. It contains easy to use [Yaml POCs](https://github.com/projectdiscovery/nuclei-templates/blob/master/cves/2022/CVE-2022-0140.yaml) for CVEs. Example:

```
id: CVE-2022-0140

info:
  name: WordPress Visual Form Builder < 3.0.6 - Unauthenticated Information Disclosure
  author: random-robbie
  severity: medium
...
requests:
  - raw:
      - |
        POST /wp-admin/admin.php?page=vfb-export HTTP/1.1
        Host: {{Hostname}}
        Referer: {{RootURL}}/wp-admin/admin.php?page=vfb-export
        Content-Type: application/x-www-form-urlencoded
        Origin: {{RootURL}}
        vfb-content=entries&format=csv&entries_form_id=1&entries_start_date=0&entries_end_date=0&submit=Download+Export+File
...
```

So along with the POCs from Trickest we can also monitor the [Nuclei template repository](https://github.com/projectdiscovery/nuclei-templates) for POCs.

### Classifying Web attacks

Along with the approaches mentioned in the Proposal we can also utilize The nuclei project to identify web CVEs, as it is a tool working around web attacks.

### Triggering Automation

Trickest provides an [atom feed](https://github.com/trickest/cve/commits/main.atom). It provides updates that were made to the trickest repo (intended for it to notify you if any specific vendor gets a CVE). which we can try and use to trigger our automation.