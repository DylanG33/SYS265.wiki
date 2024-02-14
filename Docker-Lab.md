For this week's lab using docker wasn't the hardest part surprisingly as there was only a few places where the command wouldn't work as expected. Instead most of the time troubleshooting was dealing with the differences in Ubuntu as I am more accustomed to CentOS.

some commands I learned to use:
* sudo chmod +x /usr/local/bin/docker-compose
*docker-compose up -d
*docker run -d -P training/webapp python app.py
*sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose