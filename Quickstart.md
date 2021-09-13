# Quickstart

* Use the [latest modular jar release](https://github.com/scraperflow/scraperflow/releases) or the docker image `albsch/scraperflow:latest`
* Download desired [plugin releases](https://github.com/scraperflow/scraperflow-extra) and additional [node implementations](https://github.com/scraperflow/scraperflow-extra)
* Use the [documentation](https://docs.scraperflow.server1.link/) of the official nodes for usage


# Quick Example - Github Stars

Extract stars from raw HTML data periodically.

```yml
name: ghstars
graphs:
  start:
    - type: HttpRequest
      url: "https://github.com/scraperflow/scraperflow"
      holdOnReservation: 5000
      put: response 
    - type: Regex
      regex: "\\<a.*?stargazers.*?\\>\\s.*?(\\d)+" 
      content: "{response}"
      groups: { stars: 1 }
      output: output
    - { type: Log, log: "Got {[output^0]@stars} stars", goTo: start }
```

Used nodes: [HttpRequest](https://scraperflow.server1.link/?q=docs#HttpRequest), [Regex](https://scraperflow.server1.link/?q=docs#Regex), [LogNode](https://scraperflow.server1.link/?q=docs#Log)

Save this content into `ghstars.yml` file and execute scraper in a directory only containing `ghstars.yml`:

      docker run -v "$PWD":/rt/ --rm albsch/scraperflow:latest

or use the supplied run script with the modular jar release.

This job will crash once the API of Github changes. Furthermore, it crashes on unexpected environment effects (e.g. internet outage)

Possible improvements:
* Use [WriteLineToFile](https://scraperflow.server1.link/?q=docs#WriteLineToFile) to archive data persistently
* Use another [HttpRequest](https://scraperflow.server1.link/?q=docs#HttpRequest) to generate a call to another micro service
* Use [Periodic](https://scraperflow.server1.link/?q=docs#Periodic) which creates independent flows to not crash on non-API errors