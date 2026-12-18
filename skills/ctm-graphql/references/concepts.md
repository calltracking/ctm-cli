# CTM concept index

Maps the words users say to CTM's name for the feature, a help article that
explains it, and the GraphQL fields to use. A name that starts with
`account.` is a read under `account(id:)`. A name that starts with a type,
such as `PhoneCall.transcription`, is a field to select on that object in a
read. A name with no prefix is a mutation. A row lists the main operations
for the feature, not all of them: search the schema for the CTM name to find
the others, such as archive and bulk operations, and every argument
("Finding the Right Operation" in the skill). The article links open in a browser; to read an article in an
agent, fetch it by number through the help center API.

"Not in GraphQL" means that no operation exists yet. Permissions, plan
features, and roles still apply to every field. Most descriptions state
them, but some omit a check that CTM still enforces, so a refusal is final
even when the description names no permission. By default, a machine identity can use the reads under `account(id:)` and
the mutations that take `accountId`. It cannot use user, machine identity,
or Machine Router administration
(`MACHINE_NOT_ALLOWED`), or an operation whose description says it
requires human authentication, such as live call listening ("Human
authentication required").

| User's words                                 | CTM name and help article                                                                                                                  | GraphQL                                                                                                                                                                                                                                           |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| my profile, personal settings, preferences   | [Managing Users](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6056929218701-Managing-Users) | A signed-in person uses `viewer` for their profile and preferences, `account.my.profile` for settings effective in an account, and `updateUserPreferences` for call log and mobile activity display. |
| call, call log, call history, conversation   | Activity: [Activity Log Details](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/7145144368781)                                  | `account.activities`, `account.activity`, `account.phoneCall`                                                                                                                                                                                     |
| text, SMS, chat, web form                    | Activity kinds: [Sending and Receiving Text Messages](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6473884046605)             | `account.textMessage`, `account.chatActivity`, `account.formSubmission`; form answers in `FormSubmission.fields`                                                                                                                                  |
| end a live web chat from Live Conversations | [Live Conversations](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/44080643503757-Live-Conversations) | `endLiveConversation` queues a chat end for viewers with Live Conversations access and activity visibility. Use `account.liveConversationCall` to check the status after the job runs. |
| transcript, summary, recording               | Call transcription: [Call Transcriptions](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6184575122957)                         | `PhoneCall.transcription`, `PhoneCall.transcriptSegments`, `PhoneCall.summary`, `PhoneCall.recordingPlaybackUrl`                                                                                                                                  |
| call settings, transcription key terms | Call Settings | `Account.flows.callSettings`, `callSetting`, `defaultCallSetting` → `keyterms` (post-call), `liveKeyterms` (live), `transcribeLive` |
| tag, label, flag a call                      | Tags: [Using Tags to Organize Activities](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/7011136506381)                         | `addActivityTags`, `removeActivityTags`; `PhoneCall.tags` reads a call's current tags (null when the Hide Tags call log access hides them).                                                                                                       |
| note, comment                                | Contact note: [Notes and Call Scoring in the Softphone](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6217413465357)           | `addActivityNote`                                                                                                                                                                                                                                 |
| disposition, outcome, rating, lead quality   | Score and reporting tag: [Call Scoring and Reporting Tags](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6517651777293)        | `scoreActivity`                                                                                                                                                                                                                                   |
| conversion, sale, revenue, deal value        | Conversion and sale value: [Call Scoring and Reporting Tags](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6517651777293)      | `scoreActivity` with its `converted` and `saleValue` arguments. Each `converted: true` reports the sale to ad platforms again.                                                                                                                    |
| custom field, lead field, intake answer      | Custom field in a custom panel: [Custom Fields and Custom Panels](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6179653172109) | Definitions: `account.customPanels`, `account.customFields`, `account.customField`, `account.customFieldByApiName`; create a panel with `createCustomPanel`, then create or edit its fields with `createCustomField` and `updateCustomField`. Use `updateCustomFieldPickerOptions` to replace a picker’s choices. Use `releaseCustomField` to remove a field from active use and retain its values. Custom object records: `account.customObjects.records`, `account.customObjects.record`, and `account.customObjects.nearby`. Use `createCustomPanel`, `updateCustomPanel` and `destroyCustomPanel` to manage panels. Callers who can manage a panel can read its action configuration under `CustomPanel.management.actions`. A caller who can read the panel but lacks that permission gets its common fields and a `FORBIDDEN` error at the null `management` field. Create and update take `actions` in the mutation input. Omit `actions` from the update input to keep the existing list. Update and delete require the account and panel IDs. Use `applyCustomPanelTemplate` with a required `idempotencyKey` to install the Live Conversations feedback fields. `updateCustomPanel`, `destroyCustomPanel`, and `applyCustomPanelTemplate` return structured `errors` (`code`, `message`, `path`). A call's values: `PhoneCall.customFieldValues` reads them, `saveActivityCustomFields` saves Call and Contact fields (all values or none; refused values come back in `fieldErrors` with a code). `account.liveConversationPanelFields` and `saveLiveConversationPanel` are Live Conversations feedback: they take only a panel marked for live conversations (`CustomPanel.liveConversationsPanel`) and refuse any other panel with `Live panel not found` |
| send a text, text back                       | Text message: [Sending and Receiving Text Messages](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6473884046605)               | `sendTextMessage`                                                                                                                                                                                                                                 |
| legacy text trigger, SMS trigger             | Text Trigger: [Change History and Versions](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6514809591181-Change-History-and-Versions) | `account.automation.textTriggers` lists IDs and names. Requires an account or agency administrator, an account API User, or eligible CTM support staff. |
| call someone, outbound call for an AI agent  | AgentDialer intent                                                                                                                         | `submitAgentDialerIntent`, `concludeAgentDialerIntent`                                                                                                                                                                                            |
| smart dialer, outbound dial list, preview dialer | Smart Dialers: [Smart Dialers](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6516083742221-Smart-Dialers) | `account.outreach.dialers`, `account.outreach.dialer`, `Dialer.numbers`; configure with `createDialer` and `updateDialer`. Create saves a stopped dialer. |
| outbound caller ID pool, rotating caller ID | [Outbound Campaigns](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6217616787085-Assigning-an-Outbound-Number-to-an-Agent) | `account.outreach.outboundCampaigns`, `account.outreach.outboundCampaign`, `createOutboundCampaign`, `updateOutboundCampaign`. On a non-sticky rotating campaign, use `bestMatchNumber(toNumber:)` to preview an eligible caller ID. |
| callback, call list for agents, power dial   | Lead Reactor task: [LeadReactor](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/20454884629645)                                 | `account.leadReactors`; set up with `createLeadReactor` (it starts stopped), then `startLeadReactor` (`stopLeadReactor` pauses it); tasks with `createLeadReactorTask`, `bulkCreateLeadReactorTasks`, `bulkCreateLeadReactorTasksFromContactList`; `cancelLeadReactorTasks` cancels queued tasks by ID or phone number |
| contact list, lead list                      | Contact list: [Contact Lists](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6519438031885)                                     | Read lists with `account.contactLists` or `account.my.personalContactList`. On `account.contactList`, read `members` (with optional authorized `currentContact`) and `history`, filter the roster through `contacts`, or check a phone number with `containsPhoneNumber`. Use `createContactList` to create an empty list. To attach history during creation, pass the ID of a deleted list version from the same account as `restoreVersionId`. Use `updateContactList` to rename a list and `destroyContactList` to delete it. Add a contact or visible call to your personal list with `addContactListMember`, import/batch-remove/clear with `updateContactListMembers`, or remove one membership by ID with `removeContactListMember`. |
| transfer, warm transfer, connect to a person | Live transfer: [Call Transfers](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/16713009122701)                                  | `requestLiveCallTransfer`                                                                                                                                                                                                                         |
| hold, hang up                                | Hold and hang-up: [Putting a Call on Hold](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6514663570189)                        | `setLiveCallerHold`, `hangUpLiveCaller`                                                                                                                                                                                                           |
| tracking number, phone number, line          | Tracking number: [Tracking Numbers](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/24301103717901)                              | Use `account.numberInventory.search` to find a local voice number. The buyer must confirm the exact number, carrier, payer, costs and possible balance replenishment before `purchaseTrackingNumber`. Use the purchase screen for capped accounts or unavailable terms. Save the inputs and key before submission. The key protects CTM order submission only. A carrier request can still repeat after a timeout. For 24 hours, the same buyer and account can recover a recorded result with the original inputs and key. Never resubmit an uncertain order or try a new key to recover it. Check `account.numberInventory.purchase` and verify exact ownership in `account.virtualPhoneNumbers`. Investigate any unresolved or expired result. An order does not activate routing. See [Configure a first tracking number route](#configure-a-first-tracking-number-route) to send inbound calls to an existing destination. |
| create, pause, resume, or retire tracking source | Tracking source settings and lifecycle: [Overview of Tracking Sources](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6179656741389) | Read settings on `TrackingSource.configuration` via `account.trackingSource` or `account.trackingSources`; create with `createTrackingSource`, pause or resume assigned numbers with `pauseTrackingSource` or `resumeTrackingSource`, and retire with `destroyTrackingSource`. |
| ad source, campaign, marketing channel       | Tracking source: [Overview of Tracking Sources](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6179656741389)                   | `account.trackingSources`; on a call, `PhoneCall.sourceName` (tracking source) and `PhoneCall.attribution.campaign` (ad campaign)                                                                                                                 |
| number swap, DNI, website number             | Target number: [Target Numbers](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6415815329805)                                   | `account.targetNumbers` (its `status` says whether the number swaps), `account.targetNumber`; per source, `account.targetNumberSources`. Create an unassigned website match with `createFlowsTargetNumber`. |
| receiving number, forwarding destination | [Receiving Numbers](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/12407263709069-Receiving-Numbers) | `account.flows.receivingNumbers`, `account.flows.receivingNumber`. Use the `trackingNumber` filter to find the destinations assigned to a tracking number. |
| team settings, dial-from choices, desk mode quick links | Softphone profile assignments in [Team Settings](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6476004210445-Team-Settings) | `SoftphoneProfile.assignments` (through `account.softphoneProfile` or `account.softphoneProfiles`) reads the configured campaigns and account-owned number assignments and custom Desk Mode quick links. Use a Team Settings manager with a human sign-in. |
| number pool, dynamic number pool | Number Pools: [Number Pools](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/26589720209293) | `account.attribution.numberPools`, `account.attribution.numberPool` read pool configuration. Requires human authentication and Number Pools read permission. |
| port a number, porting, port status | Port Numbers: [Porting Numbers to CTM](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/29722350923405) | `account.telephony.numberPorts`, `account.telephony.numberPort` read account port requests. |
| SIM, SIM card, SIM registration | SIM Cards | `account.telephony.simCards`, `account.telephony.simCard` read SIM assignments on visible tracking numbers. |
| agent, rep, staff member                     | User: [Managing Users](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6056929218701)                                            | `account.users`; manage with `createUserAccountMembership`, `updateUserAccountRole`, `removeUserAccountMembership`                                                                                                                                |
| receiving number, agent dial routing, phone region | User call handling: [Managing Users](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6056929218701) | `account.organization.dialSettings` reads the receiving number and no-answer routing. Update the softphone region with `updateUserOutboundPhoneRegion` and the user's Lead Reactor task priorities with `updateUserLeadReactorPriorities`. These operations require human authentication. |
| prerecorded greeting, voicemail drop | Outbound voicemail: [Pre-Recorded Outbound Voicemail Messages](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6111502342541-Pre-Recorded-Outbound-Voicemail-Messages) | `account.organization.dialSettings.outboundVoicemails` reads the saved greetings with permission to manage the user's account profile. |
| personal voicemail box, agent greeting | Individual inbound voicemail: [Managing Users](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6056929218701-Managing-Users) | `account.flows.voicemailBox` reads effective settings for the signed-in user or a profile they can manage. `account.flows.voicemailBoxes` lists saved boxes. |
| voicemail drop, recorded callback message | [Pre-Recorded Outbound Voicemail Messages](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6111502342541-Pre-Recorded-Outbound-Voicemail-Messages) | `account.flows.outboundVoicemail`, `account.flows.outboundVoicemails`, `createFlowsOutboundVoicemail`, `updateFlowsOutboundVoicemail`. These operations configure saved messages. |
| user group, roster | User Groups. [User Groups Setup and Utilization Guide](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/27701310917901) | `account.userGroups`, `account.userGroup`, `createUserGroup`, `updateUserGroup`, `destroyUserGroup` |
| mobile device, notification settings        | User Profile Devices: [Devices](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/23551088318861-Devices) | For your own registrations, use `account.my.devices`, `account.my.device`, and `Device.events`. Change preferences with `updateDevice`, set the registration status to off with `unregisterDevice`, or queue removal with `destroyDevice`. |
| access control group, call log access rules | Access Control Groups. [Access Control Rules](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6365118917133) | `account.accessGroups` and `account.accessGroup` read groups owned by the requested account. |
| queue, ring group, hunt group                | Call queue: [Call Queues](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6291874807565)                                         | `account.flows.queues`, `account.flows.queue`, `createFlowsQueue`, `updateFlowsQueue`, `destroyFlowsQueue` (archives); `Queue.memberships` and `Queue.trackingNumbers` list memberships. Waiting-caller totals are in `account.callersWaiting`                                                                                         |
| agent script, call script, screen pop       | Agent Scripts: [Agent Scripts](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6217887629069)                                    | `account.flows.callScripts`, `account.flows.callScript`, `createFlowsCallScript`, `updateFlowsCallScript`, `destroyFlowsCallScript`                                                                                                                |
| queue member address, queue agent address, agent area code | Call Queues: [Call Queues](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6291874807565) | `account.telephony.queueAgentAddresses` and `account.telephony.queueAgentAddress` read legacy queue address assignments. `createQueueAgentAddress` adds an assignment. |
| E911, emergency calling, emergency address | Emergency Calling: [Emergency Calling](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/46545946110733) | `account.telephony.emergencyCallingSetting` reads stored account registration settings. `account.telephony.emergencyCallingAuditLogs` reads account history. |
| IVR, phone menu, "press 1"                   | Voice menu: [Creating Voice Menus (IVRs)](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6318596456717)                         | `account.flows.voiceMenus`, `createFlowsVoiceMenu`, `updateFlowsVoiceMenu`, `destroyFlowsVoiceMenu` (archives)                                                                                                                                    |
| smart router, conditional routing            | Smart Router, called a conditional router in GraphQL                                                                                       | `account.flows.conditionalRouters` and `account.flows.conditionalRouter` show ordered routes, conditions, and visible destinations. Use `createFlowsConditionalRouter` to create a router and `updateFlowsConditionalRouter` to change its name, description, or default-route tags. |
| auto dialer, power dialer, dialing campaign  | Smart Dialer                                                                                                                               | `account.flows.smartDialers` with each dialer's status and dial counts, `account.flows.smartDialerOverview` for status counts; `startFlowsSmartDialer`, `stopFlowsSmartDialer`                                                                    |
| route bridge, route calls between accounts   | Route Bridge                                                                                                                               | `account.flows.routeBridges`, `account.flows.routeBridge`; signed-in users with permission can use `createFlowsRouteBridge` and `updateFlowsRouteBridge`.                                                                                         |
| AI receptionist, voice bot, AI agent         | VoiceAI: [VoiceAI](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/37410874369421)                                               | `account.voiceBots`, `createVoiceBot`, `updateVoiceBot`, `modifyVoiceBotToolset`                                                                                                                                                                  |
| saved AI prompt, call insights prompt        | AskAI: [Create AI Prompts for Call Insights](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/46829157583501-AskAI-Create-AI-Prompts-for-Call-Insights) | `account.intelligence.askAiAssignments` finds eligible targets. `account.intelligence.askAi` and `updateAskAi` read or edit a saved account prompt. |
| knowledge base, FAQ for the bot              | Knowledge bank: [Knowledge Banks](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/49935654206989)                                | `account.documentSources`, `account.documentSource`; set up with `createDocumentSource` (documents upload through the REST API only)                                                                                                              |
| who is on a call, wait time, live dashboard  | Live Conversations: [Live Conversations](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/44080643503757)                         | Each live call and its agents: `account.liveConversationActivities` (`LiveConversationActivity.handlingAgent`, `LiveConversationActivity.handlingAgents`); totals: `account.liveNow`, `account.callersWaiting`, `account.activitySummary`         |
| credit card, payment method, critical billing phone | Billing Settings: [Billing Settings](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/31508460580493) | `account.billing.paymentMethods`, `account.billing.paymentMethod`, and `account.billing.contact`. Direct agency payment methods are under `agency.billing` and require an agency administrator. Billing changes are made in Billing Settings. |
| plan fees, setup fee, subscription plan | Billing plan: [Billing Settings](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/31508460580493) | `account.planCatalog` shows standard fees for the Business, Marketing, and Contact plans. `account.billing.plan` identifies the plan of the billing client. `account.billing.subscription` shows that client's actual recurring charge. |
| Price Markups, agency price schedules, sub-account markup pricing | [Price Markups](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6279802199821-Creating-and-Modifying-Price-Markups) | Read `account.agencyPricing.schedule`, `account.agencyPricing.schedules`, `account.agencyPricing.setting`, and `account.agencyPricing.settings`. Use `PriceSchedule.accounts` and `PriceSetting.accounts` to page linked accounts. An agency administrator can use `createPriceSchedule` with an `idempotencyKey` to create a manual usage-based schedule. |
| Stripe payment form, sub-account pack purchase result | Agency billing | `agency.billing.stripePaymentSettings` and `agency.billing.subaccountPackPurchaseOutcome` require an agency administrator. A missing pack result can be pending, unknown, or expired. |
| report, analytics                            | Custom report: [Creating Custom Reports](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/23101831809037)                         | `account.reports`, `account.report`                                                                                                                                                                                                               |
| agent report layout, custom report column, occupancy formula | [Agent Activity](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/16675537891085-Agent-Activity) | `account.agentReporting.views`, `account.agentReporting.columns`, `account.agentReporting.occupancySetting`. Save views and columns with `createAgentActivityView` and `createAgentActivityColumn`. |
| reminder, follow-up, callback alert | [Agent Reminder Setup](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/7063284791821-Agent-Reminder-Setup) | `account.outreach.reminders` lists saved reminders, their scheduled times, and delivery methods. |
| Lambda, custom function | [CTM Lambda Functions](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6603700875661-CTM-Lambda-Functions) | Use `account.automation.lambdas` to list account Lambdas and `account.automation.lambda` to read saved metadata and daily usage. |
| trigger, automation rule                     | Trigger, called an automator in GraphQL: [Triggers](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6517103918221)               | `account.flows.automators`, `account.flows.automator`; set up with `createFlowsAutomator`, `updateFlowsAutomator`, `destroyFlowsAutomator`                                                                                                        |
| workflow revisions, workflow drafts | [Visual Workflows](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/43778778283661-Visual-Workflows-Visual-Editor-for-Triggers) | Inspect revision metadata with `account.flows.automatorRevisions` and `account.flows.automatorRevision`. Create, copy, or delete unpositioned drafts with `createFlowsAutomatorRevision`, `duplicateFlowsAutomatorRevision`, and `destroyFlowsAutomatorRevision`. Edit draft names and notes with `updateFlowsAutomatorRevision`. Use the Visual Workflows editor for workflow contents and publishing. |
| webhook                                      | Webhook: [Webhooks API Integration](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6021057338125)                               | A webhook that a trigger sends is one of the trigger's actions, in `Automator.routingRules`. `account.webhooks` lists the account's webhooks with trigger, callback URL, and disabled state. `account.webhook` reads settings, including the destination host. Use `updateWebhook` and `destroyWebhook` to manage existing webhooks. |
| Google Ads conversion settings, custom conversion groups, upload results | Google Ads Direct Connect: [Google Ads integration](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/9560126071565-Google-Ads-Direct-Connect-Integration) | `account.integrations.googleAds.conversionSettings` reads saved defaults. `updateGoogleAdsConversionSettings` changes an existing settings record. `account.integrations.googleAds.conversionGroups` and `account.integrations.googleAds.conversionGroup` read custom group metadata. `account.googleAdsConversionReport` reports outcomes for consolidated uploads. |
| Marketo, pause lead sync | Marketo: [Integrating CTM with Marketo](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6630952234125-Integrating-CTM-with-Marketo) | Human account administrators on a plan with Marketo can read saved settings with `account.integrations.marketo` and pause or resume activity sync with `setIntegrationsMarketoPaused`. |
| Salesforce or HubSpot field mapping | Saved mapping: [Salesforce Guide](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/31360185547405), [Integrating CTM with HubSpot](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6054378738445) | `account.integrations.salesforceSetting.mapping` and `account.integrations.hubspotSetting.mapping` read a saved mapping's name and destination object by ID. Use a signed-in user with access to that integration's settings. |
| field mapping, mapping set, integration fields | Integration field mappings ([Unbounce mapping setup](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6055366886285-Integrating-CTM-with-Unbounce)) | `account.integrations.mappingConfigs` and `mappingConfig` find account mapping sets for supported providers. Use `fieldMap` with both IDs to read one row. `updateIntegrationsFieldMap` edits a row and `destroyIntegrationsFieldMap` removes it. |
| Salesforce record linked to a call | Salesforce links: [Activity Log Details](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/7145144368781) | `PhoneCall.salesforceLinks` reads the latest stored links on a visible phone call (for example via `account.phoneCall`). Pass `nextBeforeLinkId` as `beforeLinkId` to continue. |
| business hours, holiday hours, holiday closure, routing schedule | Schedule: [Creating and Applying Schedules](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6372361909261) | Find weekly hours, usage counts, and paginated routing details with `account.flows.schedules` (selecting `routingDetails` for paginated windows and closure exceptions). Filter by update date with `startOn` and `endOn`, or `updatedWithin` (do not combine them). Read a single schedule's weekly windows and date exceptions with `account.flows.schedule`. Supply the complete weekly window list and an `idempotencyKey` to `createFlowsSchedule`, and complete weekly windows to `updateFlowsSchedule`. Preset schedules are excluded from updates. Delete with `destroyFlowsSchedule`. Manage individual closures with the schedule exception mutations (`createFlowsScheduleException` requires an `idempotencyKey`). See [working CLI inputs](#routing-schedule-inputs). |
| do not call, opt out, stop texting           | Do Not Call list: [Do Not Call / Do Not Text](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6587262190861)                     | `addDoNotCallNumber` adds a number to the Do Not Call list (Do Not Call create permission and, when call log access applies, permission to change blocked callers). It stops texts only when the agency unifies its do-not-contact lists; otherwise text opt-out, reading the lists, and removal are not in GraphQL |
| Instapage, Unbounce, landing page form webhook | Landing page integrations: [Integrating CTM with Instapage](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6494045316621), [Integrating CTM with Unbounce](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/6055366886285) | `account.integrations.instapage` and `account.integrations.unbounce` return whether form posts are accepted and the webhook URL. `updateIntegrationsInstapage` and `updateIntegrationsUnbounce` turn them on or off; `resetIntegrationsInstapageWebhookUrl` and `resetIntegrationsUnbounceWebhookUrl` replace a URL and each require a distinct `idempotencyKey`. Account administrators on a plan with the integration. The webhook URL is a credential |
| Shopify, store, order webhook | Shopify: [Shopify Integration](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/17620282147853) | `account.integrations.shopify` returns the connected store and its order webhooks; `enableIntegrationsShopifyWebhook` registers or removes one and requires `idempotencyKey`. Connecting a store happens in the Shopify app install. Account administrators on a plan with Shopify |
| DNC screening, scrub history, screening evidence | DNCScrub screening history | `account.dncScrubAttempts` and `account.dncScrubAttempt` return authorized progress, frozen inputs and result revisions; `requestDncScrubExport` requests a private filtered CSV. Requires integration administration and source-list access; batch exports also require all-list access. This API does not initiate screening or calls |
| Check a number before a manual call, manual DNC verification | DNCScrub manual-call verification | `account.dncScrubManualCallConfiguration` exposes caller opt-in and settings-link permission. `verifyDncScrubManualCall`, `account.dncScrubManualCallDecision`, and `cancelDncScrubManualCall` start, poll, or cancel the human caller’s own check. Decisions include a safe presentation category; explicit retries may link `previousAttemptId`. `recordDncScrubManualCallWarning` records presentation or dismissal using the exact server-issued decision reference. Requires current outbound calling permission. These operations never originate calls, grant overrides, or add DNC entries; call handoff rechecks and consumes the decision |
| agent available, on break, agent status      | Agent status: [Agent Status](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/7258234615565)                                      | Each agent's name and status in `account.liveConversationAgents`; counts by status in `account.liveNow`. No operation changes a status.                                                                                                           |
| keyword, landing page, UTM, website visit    | Visitor data: [Visitor Detail Panel](https://calltrackingmetrics.zendesk.com/hc/en-us/articles/7230848840461)                              | A call's ad keyword, campaign, ad group, ad content, traffic source, and medium: `PhoneCall.attribution`. When the Session Data column is hidden, CTM returns it as null with a FORBIDDEN error, so read it in its own request. Account totals: `account.visitorCallConversions` (hourly visitors, calls, conversions) and `account.visitorHeatMap`. `unlinkActivityVisitor` removes a phone call's directly linked website visit. A call's own visit and landing page are not in GraphQL. |

## Routing schedule inputs

List schedules with routing details via `ctm exec`. Omit `updatedWithin` to include schedules across all dates, or use `ctm account flows schedules list` with `--start-on` and `--end-on`.

```sh
ctm exec --variables "{\"accountId\":\"$ACCOUNT_ID\"}" <<'GRAPHQL'
query ListRoutingSchedules($accountId: ID!) {
  account(id: $accountId) {
    flows {
      schedules(first: 20, updatedWithin: { startOn: "2030-01-01", endOn: "2030-01-31" }) {
        nodes {
          id
          name
          timeZone
          routingDetails {
            federalHolidayExceptions
            stateDncExceptions
          }
        }
        pageInfo { hasNextPage endCursor }
      }
    }
  }
}
GRAPHQL
```

Use the authorized account ID. Pass a unique `idempotencyKey` (or `--generate-idempotency-key`) for create commands. Set the schedule ID from the create response before running the update and exception commands. Supply an IANA time zone, weekly windows with an end after the start, and local timestamps for closures.

```sh
ctm flows schedule create --generate-idempotency-key --input - <<EOF
{"accountId":"$ACCOUNT_ID","name":"Office hours","timeZone":"America/New_York","windows":[{"days":["MONDAY","FRIDAY"],"startMinute":540,"endMinute":1020}]}
EOF

ctm flows schedule update --input - <<EOF
{"accountId":"$ACCOUNT_ID","id":"$SCHEDULE_ID","windows":[{"days":["TUESDAY"],"startMinute":600,"endMinute":960}]}
EOF

ctm flows schedule-exception create --generate-idempotency-key --input - <<EOF
{"accountId":"$ACCOUNT_ID","scheduleId":"$SCHEDULE_ID","startAt":"2030-01-01T00:00:00","endAt":"2030-01-02T00:00:00"}
EOF
```

### Create a manual Price Markup

Use the ID of an account you can enter as that agency's administrator, with a unique `idempotencyKey` per logical create request. The input below charges a fixed amount per call and leaves number and text markup charges disabled. Amounts in cents use decimal strings.

Use `CPQ` for `costFormEntryMarkup`. GraphQL defers AskAI markup creation. Read existing AskAI markups in `account.agencyPricing.schedule.settings` or `account.agencyPricing.setting`.

```sh
ctm price schedule create <<'JSON'
{
  "accountId": "ACCOUNT_ID",
  "idempotencyKey": "manual-markup-001",
  "name": "Manual customer markup",
  "costCallMarkup": {"priceType": "CPC", "chargesEnabled": true, "costPerCallInCents": "17.25"},
  "costNumberMarkup": {"priceType": "CPN", "chargesEnabled": false},
  "costSmsMarkup": {"priceType": "CPT", "chargesEnabled": false}
}
JSON
```

### Configure a first tracking number route

Use a signed-in human editor with write access. Check that the number is active, the route is `UNSET` and the destination belongs to this account. Ask the user to confirm the number and destination before directing live calls.

```sh
ctm exec --variables '{"account":"ACCOUNT_ID","number":"TRACKING_NUMBER_ID"}' <<'GRAPHQL'
query InspectNumber($account: ID!, $number: ID!) {
  account(id: $account) {
    virtualPhoneNumber(id: $number) {
      id
      setup { revision route source activation nextAction }
    }
  }
}
GRAPHQL
```

Use the returned `setup.revision` as `expectedRevision`. Choose exactly one field in `destination`.

| Field | Existing destination | Requirements |
| --- | --- | --- |
| `receivingNumberId` | Receiving phone | Use an ordinary, unscheduled phone. CTM also sets it as the fail-safe. |
| `callQueueId` | Visible queue | The plan must support queue routing. The editor must have queue read access or manage this queue. |
| `voiceMenuId` | Voice menu | The editor must have voice menu read access. |
| `agentId` | Active human account member | The plan must support the softphone. The editor must have user read access. |
| `voicemailId` | Shared mailbox | The plan must support shared voicemail. The editor must have voicemail read access. Supply a separate `input.failsafeReceivingNumberId` only for this option. |

For example, to use a queue, replace the placeholders and choose a new idempotency key for this operation.

```sh
ctm exec --variables '{
  "input": {
    "accountId": "ACCOUNT_ID",
    "idempotencyKey": "UNIQUE_KEY",
    "trackingNumberId": "TRACKING_NUMBER_ID",
    "expectedRevision": "SETUP_REVISION",
    "destination": { "callQueueId": "CALL_QUEUE_ID" }
  }
}' <<'GRAPHQL'
mutation SetFirstTrackingNumberRoute($input: SetTrackingNumberRouteInput!) {
  setTrackingNumberRoute(input: $input) {
    changed
    resultReused
    trackingNumber {
      id
      routeType
      routeId
      failsafeNumberId
      receivingNumberCount
      setup {
        revision
        route
        source
        activation
        nextAction
      }
    }
    errors {
      code
      path
      message
    }
  }
}
GRAPHQL
```

Check both top-level and mutation errors. Retry an uncertain request with the same inputs and key. On `STALE_REVISION`, read setup again and check the current destination before acting. Use the tracking number editor to change an existing route.

A phone returns `DIRECT` and supports `assignTrackingSource` with the new revision. Other destinations return `MANAGED`. Check `routeType` and `routeId` for the selected target. CTM queues carrier updates separately. An activation of `UNKNOWN` does not confirm delivery. Verify it with an authorized test call.
