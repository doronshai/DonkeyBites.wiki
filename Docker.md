Delete list of images from registry

for i in $( curl -uadmin:aaaaaaaaaaa -X GET "https://artifactory.info:443/artifactory/api/docker/docker/v2/aaaaaa/tags/list" | perl -p -e 's/\", \"/\n/g' |grep headdetachedat | sed  "s/\"tags\"\ \:\ //" | sed "s/\[//" | sed "s/\]//"  | sed "s/\"//" | sed "s/\ //" | sort  -r ); do
curl -uadmin:aaaaaaaaaaa -X DELETE "http://artifactory.info:8081/artifactory/docker-local/aaaaaa/$i"
done