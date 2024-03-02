Once you've created a server (see [Creating a Server](./Creating-a-server.md)), and you can see this page:
![image](https://github.com/DecDuck/PolyEngine/assets/64579723/91f87214-869c-483d-85af-b2d53d7eb88f)

You're all good to go! To configure Oraxen, copy the "Access ID" and head over to your plugin's config. 

You want to find the part of the `settings.yml` that looks like this:
```yaml
  upload:
    enabled: true
    type: polymath #transfer.sh or polymath
    polymath:
      server: altas.oraxen.com # you can also host your own polymath instance
      secret: "oraxen" # change this if you host your own polymath to limit access to resource pack uploading
```

Next, swap out the `server: ...` field for the URL of your Polyengine server, and the `secret: ...` with the Access ID you copied. 

Your server is all configured!