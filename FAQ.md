# Frequently Asked Questions.

* How do I prepare Velociraptor for deployment?

  To create a deployment you need to make a deployment configuration:

  ```
  $ velociraptor config generate > server.config.yaml
  $ velociraptor --config server.config.yaml config client > client.config.yaml
  ```
  
  You now can simply install the binary using the client configuration:
  ```
  $ velociraptor.exe --config client.config.yaml service install
  ```

  You can repack the binary with the config so it is embedded in the binary. This allows you to ship a single binary and have it automatically install itself.
  ```
  $ velociraptor config repack --exe velociraptor.exe client.config.yaml my_velociraptor.exe
  $ my_velociraptor.exe service install
  ```

* I need to distribute an MSI file. How do I get one?

  Velociraptor installs itself and requires no dependencies. You can make an MSI from an executable using a tool like [https://www.exemsi.com/](https://www.exemsi.com/).  The free version of msi wrapper packages the single binary as an msi so you would need to repack the config in the binary (see above).

  Of course, repacking the config in the binary will invalidate the binary's signature. If you need to distribute a signed binary you will have to either:

   1. Resign the packed binary distribution (see above).
   2. Purchase the paid version of msi wrapper so you can pack the config file inside the MSI as well.

  In either of the above cases you would probably want to sign the MSI as well.