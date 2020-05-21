[refer](https://hyperledger-fabric.readthedocs.io/en/release-2.0/private_data_tutorial.html?highlight=private%20data)

# explicit policy setting true

`cd ../chaincode/marbles02_private/go`

`GO111MODULE=on go mod vendor`

`docker rm -f $(docker ps -a | awk '( ~ /dev-peer.*.marblesp.*/) {print }')`

`docker rmi -f $(docker images | awk '( ~ /dev-peer.*.marblesp.*/) {print }')`

`export PATH=${PWD}/../bin:${PWD}:$PATH`
`export FABRIC_CFG_PATH=$PWD/../config/`
`export CORE_PEER_TLS_ENABLED=true`
`export CORE_PEER_LOCALMSPID="Org1MSP"`
`export CORE_PEER_TLS_ROOTCERT_FILE=${PWD}/crypto-config/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt`
`export CORE_PEER_MSPCONFIGPATH=${PWD}/crypto-config/peerOrganizations/org1.example.com/users/Admin@org1.example.com/msp`
`export CORE_PEER_ADDRESS=localhost:7051`


