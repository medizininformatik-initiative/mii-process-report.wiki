Deploying the report process plugin to the DSF involves copying the process jar-file and configuring environment variables for the business process engine (BPE). Information of fixed issues and new features see [Release Notes v1.0.0.0-RC1](https://github.com/medizininformatik-initiative/mii-process-report/releases/tag/v1.0.0.0-RC1).


## Prerequisites

- A DSF installation of version 1.0.0 or higher. An installation guide can be found [here](https://dsf.dev/stable/maintain/install.html).

## Deployment

- Add the [mii-process-report-1.0.0.0-RC1.jar](https://github.com/medizininformatik-initiative/mii-process-report/releases/download/v1.0.0.0-RC1/mii-process-report-1.0.0.0-RC1.jar) to the DSF BPE folder `/opt/bpe/process`:

  ```
   wget https://github.com/medizininformatik-initiative/mii-process-report/releases/download/v1.0.0.0-RC1/mii-process-report-1.0.0.0-RC1.jar
  ```

 Make sure the process is readable by the bpe user or group, for example by executing:  
 
    ```
    sudo chmod 440 mii-process-report-1.0.0.0-RC1.jar
    sudo chown root:bpe mii-process-report-1.0.0.0-RC1.jar
    ```
    
- Modify the process exclude config in `/opt/bpe/docker-compose.yml`
    - **DIC:**
    ```diff
    @@ +45,1 @@
           DEV_DSF_BPE_PROCESS_EXCLUDED: >-
    +        medizininformatik-initiativede_reportReceive|1.0
    ```
    - **HRP:**
    ```diff
    @@ +45,2 @@
           DEV_DSF_BPE_PROCESS_EXCLUDED: >-
    +        medizininformatik-initiativede_reportAutostart|1.0,
    +        medizininformatik-initiativede_reportSend|1.0
    ```

    _Additional processes may be listed in your process exclude config._


## Configuration 

- The configuration of the report process is described [here](Process-Report-Configuration-v1.0.0.0).


## Preparations & Starting the Report Autostart/Send Process

- How to prepare the HRP DSF FHIR server as well as how to start/stop the report autostart process and to start the report send process at a DIC is described [here](Process-Report-Start-v1.0.0.0).