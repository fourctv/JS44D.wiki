So, let's get started on a new project using the REST Api component and this JS44D library.

You have a couple options to start a new Angular project that talks to 4D using these components, but the first thing is to get your 4D Database Application ready.

## Get 4D Application Ready
First download the [RESTApi component](https://github.com/fourctv/FourDRESTApi). Easier to get the .zip version, unless you want to clone the repository.
Then copy the `REST_API.4dbase` from directory `REST_API_Build/Components/` into your application's source `Components` folder, and restart your 4D Application.

Make sure you enable 4D Web Server on your application and then proceed to create/copy the host methods that are required by this component. You can use the method source files in the `Samples` folder. Create each method and import them from that folder, **not forgetting to set them as `shared with components`**.

As an alternative, you can start another copy of 4D and open the `SampleMethods.4dbase` database found in the same `Samples` directory. Then you can simply copy the methods between the two 4D instances.

Except for the `On Web Authentication` method. You'll have to add a call to `RESTOWA` to your own OWA, or create one and copy its contents from the corresponding sample.
