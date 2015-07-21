### Links for Tutorials
How to install - https://docs.docker.com/installation/centos/<br>
Getting started - https://docs.docker.com/userguide/ <br>
Continuous Integration Using Docker, Maven and Jenkins - https://learn.tutum.co/article/2/continuous-integration-using-docker-maven-and-jenkins<br>

### Most used commands
docker **ps** - Lists containers.<br>
docker **logs** - Shows us the standard output of a container.<br>
docker **stop** - Stops running containers.<br>
docker **run -d -P training/webapp python app.py** - Running a web application in Docker<br>
docker **ps -l** - Viewing our web application container<br>
docker **port** nostalgic_morse 5000 - A network port shortcut<br>
docker **logs -f** nostalgic_morse - Viewing the web application’s logs<br>
docker **top** nostalgic_morse - Looking at our web application container’s processes<br>
docker **inspect** nostalgic_morse - Inspecting our web application container<br>
docker **inspect -f** '{{ .NetworkSettings.IPAddress }}' nostalgic_morse - Inspecting by requesting a specific element<br>
docker **rm** nostalgic_morse - Removing our web application container<br>