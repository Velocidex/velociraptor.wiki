This is a collection of custom artifacts donated by the community. They are not as well tested as the officially maintained artifacts but might be useful.

Be sure to test these thoroughly prior to using them in real life.

## Registry analysis

[Hash Run Key Binaries](https://gist.github.com/scudette/dc5f142adc628d5f21f5e56d500d7935)

[Process Creation Tracking EventID 4688](https://github.com/CarlosCajigas/VelociraptorVQLs/blob/master/Custom.Windows.EventLogs.ProcessCreation.yaml)

[MUI Cache](https://gist.github.com/Satharus/262e77c04cf166578e649ee69bd34fdd)

[JumpLists - via Eric Zimmerman's JLECmd](https://gist.github.com/eduardomcm/310304d9197df1a94bc8c0de082499f3)

## Hashes

[Windows.Services.Hashes - Hash binaries of installed services](https://gist.github.com/scudette/bb642ef1a03ceed0c73b6b2031b22696)

## VSS

[Query the available Volume Shadows](https://github.com/CarlosCajigas/VelociraptorVQLs/blob/master/Custom.Windows.System.QueryVSS.yaml)

[Query and then Upload a file from a Volume Shadow](https://github.com/CarlosCajigas/VelociraptorVQLs/blob/master/Custom.Windows.System.QueryVSSUpload.yaml)

## Event logs

[Yara scan for relevant event logs](https://gist.github.com/scudette/b58a2ac2b4890bd18eedfcd900c244a7)

## Stand alone triage
In this configuration, Velociraptor can be made to automatically run and collect all needed files when double clicked.

[Uploader with memory acquisition](https://gist.github.com/scudette/6dfa5a528d43f8df1f13bae5a78862a0)

## Server Event Artifacts

[Label clients containing a username](https://gist.github.com/scudette/1ad7c6847e17e6e26a93664a92bfabd9)

[Send a Slack message when a username appears](https://gist.github.com/scudette/3a32abd19350c8fe3368661c4278869d)

[Create an alert in TheHive when an artifact returns a result](https://gist.github.com/weslambert/6c5a8a9e419d034d59990234f5bf4281)

[Auto-load updated artifacts from disk](https://gist.github.com/predictiple/a130149b400b73815ab712f5c5b0de70)

## Server admin and management

These artifacts can be run from the "Server Artifacts" screen. Collecting them performs 
some kind of management task on the server itself.

[Server.Hunts.CancelAndDelete - Cancel an inflight hunt and maybe delete all collected files](https://gist.github.com/scudette/c506bbb6c7481178e3410e7663f50355)
