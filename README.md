# Data Tidemark

Data Tidemark finds duplicate events in Splunk: exact copies of the same raw event,
where they come from, and how much daily volume they use.

![Overview](docs/screenshots/overview.png)

## Install
1. Download the latest .tgz from Releases.
2. Search head: Apps > Manage Apps > Install app from file.
   Search head cluster: extract it to $SPLUNK_HOME/etc/shcluster/apps/ on the deployer
   and run splunk apply shcluster-bundle.
3. Create the summary index tidemark_summary on your indexers.
4. Open the Getting Started dashboard and choose the indexes to analyze.

## Requirements
- Splunk Enterprise or Splunk Cloud Platform (tested on 10.6.1.1)
- Permission to create a summary index and scheduled searches

## License
Apache License 2.0. See LICENSE.

## Author
Akif Kocak, SoftwareOne

Data Tidemark is not affiliated with or endorsed by Splunk LLC.
Splunk is a trademark of Splunk LLC.
