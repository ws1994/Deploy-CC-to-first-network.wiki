# Invoke setPrivate

## org1 invoke setPrivate with org1+org2

export MARBLE=$(echo -n "{\"name\":\"marble112\",\"color\":\"blue\",\"size\":35,\"owner\":\"ws\",\"price\":112}" | base64 | tr -d \\n)

docker exec cli peer chaincode invoke -o orderer.example.com:7050 --tls --cafile /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem --peerAddresses peer0.org1.example.com:7051 --tlsRootCertFiles /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt --peerAddresses peer0.org2.example.com:9051 --tlsRootCertFiles /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt -C mychannel -n marbles2 -c '{"Args":["initMarble"]}' --transient "{\"marble\":\"$MARBLE\"}"

docker exec cli peer chaincode query -C mychannel -n marbles2 -c '{"Args":["readMarblePrivateDetails","marble112"]}'

## org1 invoke setPrivate with org1

export MARBLE=$(echo -n "{\"name\":\"marble11\",\"color\":\"blue\",\"size\":35,\"owner\":\"ws\",\"price\":11}" | base64 | tr -d \\n)

docker exec cli peer chaincode invoke -o orderer.example.com:7050 --tls --cafile /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem --peerAddresses peer0.org1.example.com:7051 --tlsRootCertFiles /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt -C mychannel -n marbles2 -c '{"Args":["initMarble"]}' --transient "{\"marble\":\"$MARBLE\"}"

docker exec cli peer chaincode query -C mychannel -n marbles2 -c '{"Args":["readMarblePrivateDetails","marble11"]}'

## org1 invoke setPrivate with org2

export MARBLE=$(echo -n "{\"name\":\"marble12\",\"color\":\"blue\",\"size\":35,\"owner\":\"ws\",\"price\":12}" | base64 | tr -d \\n)

docker exec cli peer chaincode invoke -o orderer.example.com:7050 --tls --cafile /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem --peerAddresses peer0.org2.example.com:9051 --tlsRootCertFiles /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt -C mychannel -n marbles2 -c '{"Args":["initMarble"]}' --transient "{\"marble\":\"$MARBLE\"}"

docker exec cli peer chaincode query -C mychannel -n marbles2 -c '{"Args":["readMarblePrivateDetails","marble12"]}'



## org2 invoke setPrivate with org1+org2

export MARBLE=$(echo -n "{\"name\":\"marble212\",\"color\":\"blue\",\"size\":35,\"owner\":\"ws\",\"price\":212}" | base64 | tr -d \\n)

docker exec -e CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/users/Admin@org2.example.com/msp -e CORE_PEER_ADDRESS=peer0.org2.example.com:9051 -e CORE_PEER_LOCALMSPID="Org2MSP" -e CORE_PEER_TLS_ROOTCERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt cli peer chaincode invoke -o orderer.example.com:7050 --tls --cafile /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem --peerAddresses peer0.org1.example.com:7051 --tlsRootCertFiles /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt --peerAddresses peer0.org2.example.com:9051 --tlsRootCertFiles /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt -C mychannel -n marbles2 -c '{"Args":["initMarble"]}' --transient "{\"marble\":\"$MARBLE\"}"

docker exec cli peer chaincode query -C mychannel -n marbles2 -c '{"Args":["readMarblePrivateDetails","marble212"]}'

## org2 invoke setPrivate with org1

export MARBLE=$(echo -n "{\"name\":\"marble21\",\"color\":\"blue\",\"size\":35,\"owner\":\"ws\",\"price\":21}" | base64 | tr -d \\n)

docker exec -e CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/users/Admin@org2.example.com/msp -e CORE_PEER_ADDRESS=peer0.org2.example.com:9051 -e CORE_PEER_LOCALMSPID="Org2MSP" -e CORE_PEER_TLS_ROOTCERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt cli peer chaincode invoke -o orderer.example.com:7050 --tls --cafile /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem --peerAddresses peer0.org1.example.com:7051 --tlsRootCertFiles /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt -C mychannel -n marbles2 -c '{"Args":["initMarble"]}' --transient "{\"marble\":\"$MARBLE\"}"

docker exec cli peer chaincode query -C mychannel -n marbles2 -c '{"Args":["readMarblePrivateDetails","marble21"]}'

## org2 invoke setPrivate with org2

export MARBLE=$(echo -n "{\"name\":\"marble22\",\"color\":\"blue\",\"size\":35,\"owner\":\"ws\",\"price\":22}" | base64 | tr -d \\n)

docker exec -e CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/users/Admin@org2.example.com/msp -e CORE_PEER_ADDRESS=peer0.org2.example.com:9051 -e CORE_PEER_LOCALMSPID="Org2MSP" -e CORE_PEER_TLS_ROOTCERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt cli peer chaincode invoke -o orderer.example.com:7050 --tls --cafile /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem --peerAddresses peer0.org2.example.com:9051 --tlsRootCertFiles /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt -C mychannel -n marbles2 -c '{"Args":["initMarble"]}' --transient "{\"marble\":\"$MARBLE\"}"

docker exec cli peer chaincode query -C mychannel -n marbles2 -c '{"Args":["readMarblePrivateDetails","marble22"]}'
