ICN 2020 Posters and Demos Paper #63 Reviews and Comments
===========================================================================
Paper #63 Chipmunk: Distributed Object Storage for NDN


Review #63A
===========================================================================

Overall merit
-------------
2. Weak reject

Reviewer expertise
------------------
4. Expert

Paper summary
-------------
This paper presents a design for distributed object storage over NDN.

Comments for author
-------------------
The idea is interesting, but the authors do not consider or mention how their design differs from prior related work [1], [2].

A few more comments:

1/ Why is the node name needed at the very beginning of a name? Why not using the data name directly? The NDN forwarding plane will forward consumer requests for the data to the closest copy of the data. If data needs to be transferred from one repo to another, the repo name can be used as a forwarding hint.

(name 가장 앞에 노드 이름이 필요한 이유? 데이터 이름을 사용하지 않는 이유? NDN 포워딩 플레인은 데이터에 대한 소비자 요청을 가장 가까운 데이터 사본으로 전달한다. 한 저장소에서 다른 저장소로 데이터를 전송하는 경우 저장소 이름을 포워딩 힌트로 사용할 수 있다.)

I do not understand the need to return the metadata to the consumer and then the consumer will have to send an Interest to a specific repo node. It sounds like repo nodes need to sync up so that they maintain up-to-date metadata. Is that the case? 

(소비자에게 메타데이터를 소비자에게 반환하는 필요성을 이해할 수 없고 그러면 소비자는 특정 노드로 인터레스트를 보내야 한다. 이 말은 노드가 최신 메타데이터를 유지하도록 동기화되어야 하는 것으로 들린다. 맞는가?)

Also, it is mentioned that data can be replicated across repos. Going back to my initial point, why not replicating the data and having repos announce the prefix of the data they have to the NDN network, so that consumer requests can be seamlessly forwarded to a repo that has the requested data?

(또한 데이터가 저장소간 복제가 가능하다고 언급한다. 초기 코멘트로 돌아가서, 데이터를 복제하고 (복제 데이터를 저장한) 노드가 NDN 네트워크에 가지고 있는 데이터의 프리픽스를 알리도록하여, 소비자 요청이 이미 요청된 데이터가 있는 저장 노드로 포워딩하는 것은 어떠한가?) 

2/ How is the proposed design different than DHT? 

[1] Mastorakis, S., Afanasyev, A., Yu, Y. and Zhang, L., 2017, July. ntorrent: Peer-to-peer file sharing in named data networking. In 2017 26th International Conference on Computer Communication and Networks (ICCCN) (pp. 1-10). IEEE.
[2] Ascigil, O., Reñé, S., Król, M., Pavlou, G., Zhang, L., Hasegawa, T., Koizumi, Y. and Kita, K., 2019, September. Towards peer-to-peer content retrieval markets: Enhancing IPFS with ICN. In Proceedings of the 6th ACM Conference on Information-Centric Networking (pp. 78-88).



Review #63B
===========================================================================

Overall merit
-------------
4. Accept

Reviewer expertise
------------------
3. Knowledgeable

Paper summary
-------------
The proposed demo shows an implementation of a distributed object storage over NDN to support sensors that generate large amount of data and do not have storage capability. The proposed method stores data and metadata on different nodes in the Chipmunk architecture. The decision of where to place the metadata is made by a hash calculation of the ndn_name. When the consumer wants to retrieve data, he first gets the metadata which includes information of where the data is stored.

Comments for author
-------------------
It is not mentioned clearly the motivation behind storing the data and metadata on different nodes, while it can be understood that this can be done for security reasons for instance, it will better to state the authors motivation behind it.

What is the goal of splitting the data into segments? is it to store each segment on different node? Or all segments are stored on the same node? This should be clarified in the paper.

It would be interesting to see some example of policies for data retrieval when there are multiple nodes storing the data.