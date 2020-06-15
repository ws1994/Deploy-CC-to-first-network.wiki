start all docker:
`docker start $(docker ps -a | awk '{ print }' | tail -n +2)`