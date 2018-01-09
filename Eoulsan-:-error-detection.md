Here are the most common errors detected while using Eoulsan.

### Incorrect use of workflow file
`The "whitelist" port (whitelistumi format) of step "umistepextract" is not linked`

`The "parameters" tag contains an unknown tag: step.`

### Errors linked to Docker 
`Request error: POST unix://localhost:80/containers/9324215a4a9b0f32a/start: 500`

### Errors in galaxytools / galaxy format
`Error while executing eoulsan: Unknown module: umi`

### Errors linked to CSBPC12 usage
add these options to the configuration file: 

`main.docker.mount.nfs.roots=true`

`main.docker.uri=unix:///var/run/docker.sock`

### Errors in mapping step

STAR error 102 : one of your mapper arguments is not used. Check your workflow file.

