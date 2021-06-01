Install docker in ub
apt-get update
   48  apt-get install     apt-transport-https     ca-certificates     curl     gnupg     lsb-release
   49  curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
   50  echo   "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
   51  apt-get update
   52  apt-get install docker-ce docker-ce-cli containerd.io
   53  docker ps
   54  curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
   55  chmod +x /usr/local/bin/docker-compose
   56  docker-compose
   57  history
   
   How to install gitlab
export GITLAB_HOME=/srv/gitlab
    59  mkdir gitlab
   60  cd gitlab/
   61  vi docker-compose.yml
web:
  image: 'gitlab/gitlab-ee:latest'
  restart: always
  hostname: 'gitlab.example.com'
  environment:
    GITLAB_OMNIBUS_CONFIG: |
      external_url 'http://gitlab.example.com:8929'
      gitlab_rails['gitlab_shell_ssh_port'] = 2224
  ports:
    - '8929:8929'
    - '2224:22'
  volumes:
    - '$GITLAB_HOME/config:/etc/gitlab'
    - '$GITLAB_HOME/logs:/var/log/gitlab'
    - '$GITLAB_HOME/data:/var/opt/gitlab'
export GITLAB_HOME=/srv/gitlab

docker-compose up -d


git clone https://github.com/jenkins-docs/simple-java-maven-app.git
ls
cd simple-java-maven-app/
ls


Job DSL Help URL
https://jenkinsci.github.io/job-dsl-plugin/#path/job

docker exec -it gitlab_web_1 bash

Relative path - @hashed/7a/61/7a61b53701befdae0eeeffaecc73f14e20b537bb0f8b91ad7c2936dc63562b25.git

https://github.com/gopal1409/ErricssonJenkins