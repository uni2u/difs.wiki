### commands

#### basic command
|command|description|
|:---|:---|
|ndnputfile {reponame} {ndnname} {filename}|insert|
|  ndnputfile /localhost/repo-ng /test/hello Hello.txt|insert example|
|  ndnputfile /example/repo/1 /test/hello Hello.txt|insert example
|ndngetfile {ndnname}|retrieve data|
|  ndngetfile /test/hello|retrieve example|
|ndndelfile {ndnname}|remove data|
|  ndndelfile /test/hello|remove example|

#### NFD command
|command|description|
|:---|:---|
|nfdc register /ndn udp://IP:6363 (nfd port, nfd forwards internally to the repository)|externally|
|nfdc register /localhost/repo-ng udp://127.0.0.1:7376 (repository port)|internally|
|nfdc unregister /localhost/repo-ng 782467 (=faceID, may vary)|internally|
|nfdc face create udp://172.18.0.11|face add example|
|nfdc face create udp://172.18.0.12|face add example|
|nfdc route add /example/repo/1 udp://172.18.0.11|route add example|
|nfdc route add /example/repo/2 udp://172.18.0.12|route add example|