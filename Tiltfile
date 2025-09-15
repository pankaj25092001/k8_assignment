load('ext://nerdctl', 'nerdctl_build')


nerdctl_build(
   ref='backend',
   context='./backend-app',
   dockerfile='./backend-app/Dockerfile'
)


# Apply Kubernetes manifests
k8s_yaml(helm("./charts/backend"))

k8s_resource("backend", port_forwards=3000)
