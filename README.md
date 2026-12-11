# NetworkInventoryTask
Podman fix:
1. Check Test-Path "$env:TEMP\podman\podman-machine-default-api.sock" - if true, needs fix
2. Stop VM - podman machine stop
3. Remove the file - Remove-Item "$env:TEMP\podman\podman-machine-default-api.sock" -Force
4. Start it up again - podman machine start
5. Then - podman ps, docker-compose up --build
-----------------------------------------------------------------------------------------
Jenkins fix:
1. Check for it: podman --connection podman-machine-default-root ps -a
2. Start it from there: podman --connection podman-machine-default-root start jenkins
3. Verify: podman --connection podman-machine-default-root ps/ open: http://localhost:8082