## Step 1: Install Winlogbeat

- Download the Winlogbeat zip file from the [downloads page](https://www.elastic.co/downloads/beats/winlogbeat).
- Extract the contents into `C:\Program Files`.
- Rename the `winlogbeat-<version>` directory to `Winlogbeat`.
- Open a PowerShell prompt as an Administrator (right-click on the PowerShell icon and select Run As Administrator).
- From the PowerShell prompt, run the following commands to install the service:


        PS C:\Users\Administrator> cd 'C:\Program Files\Winlogbeat'
        PS C:\Program Files\Winlogbeat> .\install-service-winlogbeat.ps1

        Security warning
        Run only scripts that you trust. While scripts from the internet can be useful,
        this script can potentially harm your computer. If you trust this script, use
        the Unblock-File cmdlet to allow the script to run without this warning message.
        Do you want to run C:\Program Files\Winlogbeat\install-service-winlogbeat.ps1?
        [D] Do not run  [R] Run once  [S] Suspend  [?] Help (default is "D"): R

        Status   Name               DisplayName

        ------   ----               -----------

        Stopped  winlogbeat         winlogbeat


## Step 2: Configure Winlogbeat

- Configure the `winlogbeat.yml` file in notepad.
- In the 'event_logs' section, specify the event logs that you want to monitor. By default, Winlogbeat is set to monitor application, security, and system logs:


        winlogbeat.event_logs
            - name: Application
            - name: Security
            - name: System


- To obtain a list of available event logs, run `Get-EventLog *` in PowerShell. For more information about this command, see the configuration details for [event_logs.name](https://www.elastic.co/guide/en/beats/winlogbeat/6.8/configuration-winlogbeat-options.html#configuration-winlogbeat-options-event_logs-name).
- Configure the output. Winlogbeat supports a variety of outputs, but typically you’ll either send events directly to Elasticsearch, or to Logstash for additional processing.
- To send output directly to Elasticsearch (without using Logstash), set the location of the Elasticsearch installation:
- If running winlogbeat on Elasticsearch, input the credentials that where supplied in the `winlogbeat.yml` file.


        cloud.id: "staging:dXMtZWFzdC0xLmF3cy5mb3VuZC5pbyRjZWM2ZjI2MWE3NGJmMjRjZTMzYmI4ODExYjg0Mjk0ZiRjNmMyY2E2ZDA0MjI0OWFmMGNjN2Q3YTllOTYyNTc0Mw=="


- If Elasticsearch and Kibana are secured, set credentials in the winlogbeat.yml config file before you run the commands that set up and start Winlogbeat.


        cloud.auth: "elastic:YOUR_PASSWORD"


- After you save your configuration file, test it with the following command.


        PS C:\Program Files\Winlogbeat> .\winlogbeat.exe test config -c .\winlogbeat.yml -e


## Step 3: Configure Winlogbeat to use Logstash






