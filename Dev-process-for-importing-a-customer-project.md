1. Pull the latest changes from XSK project.
1. To run the application against Hana instance you should replace the parameters **HANA_URL**, **HANA_USERNAME** and **HANA_PASSWORD** in Env-variable.env file with the ones that is correct for your trial Hana instance account.
1. Build the project with the command 
`mvn -T 1C clean install -Dmaven.test.skip=true -DskipTests -Dmaven.javadoc.skip=true`
1. Start Docker app.
1. Change the directory in XSK project to /releng/server and build a docker image tagged with name "dirigiblelabs/xsk" with the command: `docker build -t dirigiblelabs/xsk .` .
1. To run the docker image execute: 
`docker run -p 8080:8080 -p 8000:8000 --rm -e JPDA_ADDRESS=0.0.0.0:8000 -e JPDA_TRANSPORT=dt_socket --env-file env-variables.env dirigiblelabs/xsk`
1. XSK should be reachable on `http://localhost:8080/services/v4/web/ide/index.html`
1. Go to Import tab where you can import compressed zip file of the customer project.(You can find them uploaded in XSK MS Teams channel under `General->Files->XSC Projects`)
1. Drag and drop the file in the import area and press Upload All button.
1. The process could take several minutes dependending on the size of the project. (There is a limitation of the project's size that can be uploaded though)
1. Refresh the browser and the project directory structure should be visible in the Workspace tab.
1. Once the project is imported press Publish all button to triger the process of migration.
1. During the process of migration you can check the Problems view (Problems Facade) for any errors that might pop up.