# Hello from Kaien

Deploy the nginx welcome page on your own Linux server with
[Kaien](https://github.com/dengel-dev/kaien). This is a single Score
workload. It uses the official nginx Alpine image pinned to a multi-platform
digest for Linux amd64 and arm64. No build worker, API keys or database.

Point a second DNS name at your Kaien server. Replace hello.example.org
below and run as the controller operator.

```sh
kaien deploy --repository dengel-dev/kaien-hello --domain hello.example.org
curl -fsS https://hello.example.org/
```

Check the proposed hostname, Git revision, image digest and port 80 before
confirming. Allow time for certificate issuance. Expect "Welcome to nginx!"
in the HTML. Kaien handles public HTTPS and forwards to nginx inside Docker.
