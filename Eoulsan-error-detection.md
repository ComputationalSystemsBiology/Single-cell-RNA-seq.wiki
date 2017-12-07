Here are the most common errors detected while using Eoulsan.

### Incorrect use of workflow file
`Error while executing eoulsan: The "whitelist" port (whitelistumi format) of step "umistepextract" is not linked`
`Error while executing eoulsan: the "parameters" tag contains an unknown tag: step.`

### Errors linked to Docker 
`Error while normalizing expression data: Error while running differential analysis: com.spotify.docker.client.DockerRequestException: Request error: POST unix://localhost:80/containers/9324215a4a9b0f32ad7a775e7e128f1f87dd7fcd27601b26ba88bd0a5aca7227/start: 500`

### Errors in galaxytools / galaxy format
`Error while executing eoulsan: Unknown module: umi`

### Errors linked to CSBPC12 usage
add these options to the configuration file: 
`main.docker.mount.nfs.roots=true`
`main.docker.uri=unix:///var/run/docker.sock`

