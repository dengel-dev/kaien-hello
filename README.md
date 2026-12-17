# Hello from Kaien

Deploy the nginx welcome page over HTTPS on your own Linux server.
[score.yaml](score.yaml) pins the official nginx image for x86_64 and
arm64. You don't need a build worker, registry credentials or a Dengel account.

## Deploy the sample

Use the [Kaien quick start](https://github.com/dengel-dev/kaien#quick-start)
to install Kaien. Point a second DNS name directly at the same server for
the app. Keep TCP ports 80 and 443 open.

In your interactive SSH session, run this command as written. The installer
adds a launcher that asks for the app hostname and checks public HTTPS.

```sh
sudo kaien deploy \
  --repository \
dengel-dev/\
kaien-hello
```

Enter the app hostname without `https://`. Use a different name from the
dashboard. Review the hostname, Git revision, image digest and container
port 80, then confirm with `y`. On a fresh controller, Kaien may restart
briefly to load the first app certificate.

## Check HTTPS

Wait for `Live:`. Replace `hello.example.org` below with the hostname from
that URL. Expect `<title>Welcome to nginx!</title>`.

```sh
curl -fsS \
  https://\
hello.example.org/ |
  grep '<title>'
```

Installed the binary manually? Follow the
[manual deployment and certificate steps](https://github.com/dengel-dev/kaien/blob/main/docs/installation.md#manual-verified-install).
They include the explicit `--domain` option needed without the launcher.
