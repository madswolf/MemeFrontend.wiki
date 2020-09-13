### To mount the remote filesystem on local machine (and allow access through wsl)

sshfs -o allow_other remoteuser@host: mountlocation/

### To run a reverse tunnel that is up permanently (with 20ms check interval)
autossh -f -T -N -M keep_alive_port -o ServerAliveInterval=20 -R vps_to_origin_port:localhost:origin_ssh_port vps_user@vps_ip

