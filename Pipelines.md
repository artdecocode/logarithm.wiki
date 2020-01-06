Pipelines are processing plugins that can modify data as it comes in. A number of plugins can be enabled for a pipeline, but _Logarithm_ is recommended to be used with `info` pipeline, that consists of GeoIP processor and User-Agent parser.

## On This Page
<a name="table-of-contents"></a>

- [On This Page](#on-this-page)
- [Pipelines, `-P`](#pipelines--p)
- [Add Pipeline, `-p`](#add-pipeline--p)
- [Remove Pipeline, `-d`](#remove-pipeline--d)

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/0.svg]]
</a></p>

## Pipelines, `-P`

Shows existing pipelines.

```console
user:~$ logarithm es.local:9200 -P
```

<pre>Fetching the list of pipelines<a id="_ind0" href="#_ind0"><img src=".documentary/indicatrix.gif"></a>
Name  Description               Processors                              
info  IP Address And UserAgent  geoip: ip                               
                                user_agent: headers.user-agent</pre>

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/1.svg]]
</a></p>

## Add Pipeline, `-p`

Creates a new pipeline with `geoip` and `user_agent` processors.

```console
user:~$ logarithm es.local:9200 -p info2
```

<pre>Creating a pipeline info2<a id="_ind2" href="#_ind2"><img src=".documentary/indicatrix.gif"></a>
Pipeline info2 created.</pre>

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/2.svg]]
</a></p>

## Remove Pipeline, `-d`

Removes the pipeline with the given name.

```console
user:~$ logarithm es.local:9200 -p info2 -d
```

<pre>Are you sure you want to delete pipeline info2 (y/n): [n] y
Removing info2 pipeline<a id="_ind1" href="#_ind1"><img src=".documentary/indicatrix.gif"></a>
Pipeline info2 removed.</pre>
