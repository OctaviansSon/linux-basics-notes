# Users and Groups

useradd devuser
passwd devuser

groupadd devops
usermod -aG devops devuser

id devuser
groups devuser
