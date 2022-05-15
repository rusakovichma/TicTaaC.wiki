## TicTaaC (Threat-Modeling-as-a-Code in a Tick)
TicTaaC solution may be used to identify threats related to an application architecture, design and development process.
TicTaaC Core will automatically generate threats classified by _Microsoft STRIDE_ and _OWASP Top 10_
according to the provided data flow diagram file described in a special lightweight format.

## Usage
**TicTaaC Core [--help] <br>**
**[--threatModel <file>] [--out <file>] [--outFormat <format>][--mitigations <file>] <br>**
**[--failOnThreatRisk <score>] [--threatsLibrary <path>] <br>**
**[--threatsLibraryAccessUsername <username>] [--threatsLibraryAccessPassword <password>]**

| Parameter                                    | Description |
|:--                                           |:--|
| -h, --help                                   |Print this help message   |
| --threatModel <file>                         |(Mandatory) [Data flow diagram file](https://github.com/rusakovichma/TicTaaC/tree/master/expl/) to process.   |
| --out <file>                                 |(Optional) The folder to write report to. This defaults to the current directory.   |
| --outFormat <format>                         |(Optional) The report format (HTML, JSON). The default is HTML.  |
| --mitigations <file>                         |(Optional) The file with [the mitigation strategy](https://github.com/rusakovichma/TicTaaC/blob/master/expl/mitigations.yml) for the corresponding threats from the report.|
| --failOnThreatRisk <score>                   |(Optional) Specifies if the build should be failed if a Threat Risk above a specified level is identified (Low, Medium, High). By default the build will never fail.|
| --threatsLibrary <path>                      |(Optional) The path to the file with the rules containing [threat-generating logic](https://github.com/rusakovichma/TicTaaC/blob/master/src/main/resources/threats-library/default-threats-library.yml). It may be a path to a local file, a web-resource file path or a classpath.|
| --threatsLibraryAccessUsername <username>    |(Optional) If web-resource file with the rules protected with authorization, specify this parameter. |
| --threatsLibraryAccessPassword <password>    |(Optional) If web-resource file with the rules protected with authorization, specify this parameter. |
| -v, --version                                |Print the version information.   |