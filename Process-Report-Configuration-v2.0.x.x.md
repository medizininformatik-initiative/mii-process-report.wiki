The report process can be configured using the following mandatory and optional environment variables depending on the organization's role. Add the necessary environment variables to the `/opt/bpe/docker-compose.yml` file of your BPE.

**Important:**

- FHIR store client configurations can now be created once and then referenced and reused in processes via their IDs.  [A guide with examples](https://dsf.dev/operations/v2.1.0/bpe/fhir-client-connections.html) is provided on the DSF BPE deployment documentation.
- To receive eMail notifications, configure the [e-mail environment variables](https://dsf.dev/operations/latest/bpe/configuration.html) described as part of the DSF BPE deployment starting with `DEV_DSF_BPE_MAIL_...`.


## DIC Mandatory

### DE_MEDIZININFORMATIK_INITIATIVE_REPORT_DIC_FHIR_SERVER_ID
- **Property:** de.medizininformatik.initiative.report.dic.fhir.server.id
- **Required:** Yes
- **Processes:** medizininformatik-initiativede_reportSend
- **Description:** The ID of a DIC FHIR server from the main DSF configuration as 'DSF FHIR Client'
- **Example:** `dic-fhir-store`

## DIC as Needed

### DE_MEDIZININFORMATIK_INITIATIVE_REPORT_DIC_EMAIL_ENABLED
- **Property:** de.medizininformatik.initiative.report.dic.email.enabled
- **Required:** No
- **Processes:** medizininformatik-initiativede_reportSend
- **Description:** To receive e-mails as dic, set to `true`
- **Example:** ``
- **Default:** `false`

### DE_MEDIZININFORMATIK_INITIATIVE_REPORT_DIC_HRP_IDENTIFIER
- **Property:** de.medizininformatik.initiative.report.dic.hrp.identifier
- **Required:** No
- **Processes:** medizininformatik-initiativede_reportSend
- **Description:** The identifier of the HRP which should receive the report
- **Recommendation:** Only configure if more than one HRP exists in your network
- **Example:** `forschen-fuer-gesundheit.de`

### DE_MEDIZININFORMATIK_INITIATIVE_REPORT_DIC_STATUS_TIMER_INTERVAL
- **Property:** de.medizininformatik.initiative.report.dic.status.timer.interval
- **Required:** No
- **Processes:** medizininformatik-initiativede_reportSend
- **Description:** The period the process waits to receive the status from the HRP, must be an ISO 8601 time duration pattern
- **Example:** ``
- **Default:** `PT45M`

## HRP Mandatory

There are no mandatory configuration parameters for the HRP.

## HRP as Needed

### DE_MEDIZININFORMATIK_INITIATIVE_REPORT_HRP_EMAIL_ENABLED
- **Property:** de.medizininformatik.initiative.report.hrp.email.enabled
- **Required:** No
- **Processes:** medizininformatik-initiativede_reportReceive
- **Description:** To receive e-mails as hrp, set to `true`
- **Example:** ``
- **Default:** `false`