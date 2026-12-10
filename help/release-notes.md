---
title: '[!DNL Adobe Marketo Qualifier] – Versionshinweise'
description: Neue Funktionen in [!DNL Adobe Marketo Qualifier].
feature: Agentic AI, Sales Insights, Account Journeys
role: User
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 92d32a16dfd0db17d152b5c50deea23c08e0c55f
workflow-type: tm+mt
source-wordcount: '1228'
ht-degree: 8%
---
# [!DNL Adobe Marketo Qualifier] – Versionshinweise

## Bevorstehende Version

Der Veröffentlichungstermin für diese Updates ist noch festzulegen.

* Schreiben Sie Touchpoint-E-Mails im neuen Editor mit fester Kopie, KI-geschriebenen Abschnitten oder beidem. Personalisieren Sie Betreffe und Textkörper mit CRM- und Marketo-Token und Fallback-Text, fügen Sie Ihren Buchungs-Link ein und zeigen Sie eine Vorschau der E-Mail für einen Interessenten an, bevor Sie Interessenten hinzufügen. [Weitere Informationen](outbound-workflows.md#step-3-generate-and-review-touchpoints).
* Entwürfe auf der neu gestalteten Seite „Touchpoints überprüfen“ überprüfen. Ermitteln Sie, welche potenziellen Kunden alle Prüfungen bestanden haben, zur Überprüfung gekennzeichnet wurden oder nicht generiert werden konnten, und vergleichen Sie die Bewertungen in fünf Qualitätsprüfungen. Verwenden Sie spezifisches Feedback, um Entwürfe zu korrigieren, die Überprüfung zu überspringen, wenn ein Entwurf als geschrieben gilt, oder um Entwürfe für ausgewählte Interessenten neu zu schreiben. [Weitere Informationen](outbound-workflows.md#review-and-refine-generated-emails).
* Die Registerkarten „Übersicht“ in „Ausgehende Workflows und Ausgehende Leistung“ werden für Ihre eigenen Ergebnisse geöffnet und zeigen dieselben Zahlen für „Aktive Interessenten“ und „Besprechungen gebucht“ für denselben Filter und denselben Zeitraum. Löschen Sie den Filter, um Ihre gesamte Organisation anzuzeigen. Sortieren Sie die Tabelle Kampagnen in Ausgehende Leistung nach einer beliebigen Spalte. [Weitere Informationen](performance.md#overview-tab).

## Version November 2026

* Zeigen Sie Details des verknüpften Kontakts jedes Leads in der Liste Leads an, filtern Sie Leads nach Kontakt- und Kontofeldern und personalisieren Sie E-Mails an Leads mit Kontakt- und Konto-Token. [Weitere Informationen](prospects.md#show-contact-details-in-the-leads-list).
* Interessenten aus Select werden gesammelt, wenn Sie sie zu einem ausgehenden Workflow hinzufügen oder ihre E-Mails genehmigen. Klicken Sie bei gedrückter Umschalttaste, um einen Bereich auszuwählen, wenn Sie einen potenziellen Kunden hinzufügen. [Weitere Informationen](outbound-workflows.md#step-5-add-prospects-and-start-email-generation).
* Gebuchte Meetings, LinkedInMails und Telefonanrufe aus ausgehenden Workflows werden jetzt als Aktivitäten in [!DNL Marketo Engage] angezeigt, sodass Marketing-Fachleute sie in Smart Lists, Triggern und Berichten verwenden können. [Weitere Informationen](integrations.md#configure-activity-sync-outbound-mapping).
* Beschreiben Sie Smart-Audience(Beta)-Konten mit Ihren eigenen CRM-Kontofeldern, einschließlich benutzerdefinierter Felder und der Auswahllistenwerte Ihres Unternehmens wie „Branche“. [Weitere Informationen](smart-audience.md#describe-and-preview-accounts).
* Suchen Sie nach Team-Mitgliedern auf der Registerkarte E-Mails der Outbound-Leistung, um die E-Mail-Ergebnisse eines Vertreters schnell zu finden. [Weitere Informationen](performance.md#emails-tab).
* Interessenten buchen jetzt Meetings auf Ihrer eigenen Buchungsseite in [!DNL Adobe Marketo Qualifier], wobei die Öffnungszeiten Ihres Outlook- oder Google-Kalenders in ihrer Zeitzone angezeigt werden. Ihr Buchungs-Link wird zu den Outreach-E-Mails für Sie hinzugefügt, jede Buchung wird gezählt, einschließlich Buchungen aus weitergeleiteten E-Mails, und gebuchte Meetings werden an einem Ort aufgelistet. [Weitere Informationen](outbound-workflows.md#meeting-booking).
* CRM-Felder, die mit einem anderen Datensatz verknüpft sind, z. B. „Inhaber“, „Erstellt von“, „Kampagne“ und „Übergeordnetes Konto“, zeigen jetzt den Namen des Datensatzes in Interessentenlisten, auf Seiten potenzieller Kunden und in der E-Mail-Personalisierung an. Administratoren können die Filterung von verknüpften Feldern und Zahlenfeldern ermöglichen, sodass Interessenten nach Namen filtern, Kontakte nach den verknüpften Datensätzen ihres Kontos filtern und nach Zahlen wie „Nein“ filtern können. der Mitarbeiter. [Weitere Informationen](prospects.md#filter-and-find-prospects).
* Senden Sie Leads von [!DNL Marketo Engage] an [!DNL Marketo Qualifier], indem Sie den Flussschritt **[!UICONTROL An Marketo Qualifier senden]** an eine beliebige intelligente Trigger- oder Batch-Kampagne ohne einzurichtende Webhook- oder API-Anmeldeinformationen hinzufügen. Leads, die mit einem ausgehenden Workflow übereinstimmen, werden dem Verantwortlichen zur Überprüfung empfohlen. [Weitere Informationen](marketing-highlights-setup.md).
* Beschreiben Sie, wen Sie im Klartext erreichen möchten, und verwandeln Sie ihn in CRM-Lead- und Kontaktfilter, verwenden Sie jeden Lead- und Kontaktfilter beim ausgehenden Workflow-Targeting und zeigen Sie vor dem Speichern eine Vorschau der passenden Interessenten an. [Weitere Informationen](outbound-workflows.md#step-2-configure-targeting-filters).
* Filtern Sie Interessenten in Textfeldern wie Auftragstitel und E-Mail nach mehreren Werten gleichzeitig, mit bis zu fünf Werten pro Filter. [Weitere Informationen](prospects.md#filter-and-find-prospects).
* KI-Antwortentwürfe für Interessentenantworten direkt von einem ausgehenden Workflow aus überprüfen, bearbeiten und senden oder Entwürfe ablehnen, die nicht passen. [Weitere Informationen](outbound-workflows.md#review-and-send-ai-draft-replies).
* Installieren Sie [!DNL Adobe Marketo Qualifier] in Salesforce oder Microsoft Dynamics 365 und fügen Sie ausgehende Workflows oder Marketo-Kampagnen über Salesforce-Listenansichten und -Datensatzseiten Interessenten hinzu. [Weitere Informationen](crm-plugin-setup.md).
* Schnellere ersten Schritte mit Smart Audience (Beta): Eine Einführung, Optionen zum schnellen Hinzufügen beim Erstellen einer Zielgruppe und klarere Listen mit Datensatzzählungen, einer Kontospalte, die angezeigt wird, und farbcodierten Scores. [Weitere Informationen](smart-audience.md).
* Finden und priorisieren Sie die richtigen Accounts und Leads mit Smart Audience (Beta). Beschreiben Sie die gewünschten Konten in verständlicher Sprache, fügen Sie CRM-Daten und Wachstumssignale hinzu, prüfen Sie bewertete Leads und fügen Sie sie einem ausgehenden Workflow hinzu. [Weitere Informationen](smart-audience.md).
* Filtern Sie Kontakte nach Account-Feldern neben Kontakt- und Opportunity-Feldern, um die richtigen Kontakte zu finden und Outbound-Workflows genauer anzusprechen. [Weitere Informationen](prospects.md#filter-and-find-prospects).
* Kontakte zeigen den zugehörigen Konto- und Eigentümernamen an, und die Seite eines Interessenten zeigt jetzt 90 Tage Marketing-Aktivität an, von 30 Tagen. [Weitere Informationen](prospects.md#review-prospect-details).

## 10-08-2026

Diese Version umfasst:

* Verwenden Sie einen ausgehenden Workflow erneut oder ändern Sie die Touchpoints eines laufenden Workflows, duplizieren Sie ihn und bearbeiten Sie die Kopie. Die Kopie beginnt als privater Entwurf ohne Interessenten, und der ursprüngliche Workflow bleibt unverändert. [Weitere Informationen](outbound-workflows.md#duplicate-an-outbound-workflow).
* Konfigurieren Sie ausgehende Workflows in einem kompakten Layout mit Navigation zwischen Ziel, Targeting, Touchpoints und Einstellungen. [Weitere Informationen](outbound-workflows.md#create-an-outbound-workflow).
* Anfragen zum Löschen von Opt-outs in E-Mail-Antworten werden automatisch erkannt. Der Interessent wird als „Opt-out“ markiert und es werden keine weiteren Touchpoints gesendet. [Weitere Informationen](outbound-workflows.md#opt-out-requests-in-replies).
* Bereiten Sie sich auf Meetings mit einem einzigen Brief vor, der Web-Recherche und produktspezifische Fallstudien mit Gesprächspunkten kombiniert, die nach Relevanz und Quellen sortiert sind. [Weitere Informationen](prospects.md#generate-meeting-prep).
* Generierte E-Mails werden anhand von Qualitätsrichtlinien geprüft und bei Bedarf neu geschrieben, bevor Sie sie überprüfen. Sie überprüfen, bearbeiten und genehmigen weiterhin jede E-Mail, bevor sie gesendet wird. [Weitere Informationen](outbound-workflows.md#review-and-refine-generated-emails).

## 09-22-2026

Diese Version umfasst:

* Zeigen Sie [!DNL Marketo Sales Insights]- und Agentendaten im eingebetteten CRM-Plug-in an und fügen Sie Interessenten zu [!DNL Marketo Qualifier] hinzu. [Weitere Informationen](admin-settings.md#crm-mcp-and-the-embedded-plugin).
* Priorisieren Sie CRM-Leads mit Best Bets, „Meine Merkliste“, Web-Aktivität, E-Mail-Interaktion und Webinar-Aktivität. [Weitere Informationen](admin-settings.md#prioritize-leads-in-the-crm-plugin).
* Abrufen von Empfehlungen für potenzielle Kunden, deren Aktivität [!DNL Marketo] den Zielgruppenkriterien eines ausgehenden Workflows entspricht. Der Eigentümer prüft und genehmigt Interessenten vor der Registrierung und der Kontaktaufnahme. [Weitere Informationen](outbound-workflows.md#automatically-enroll-prospects-from-marketing-highlights).
* Überprüfen Sie den Interessentenkontext, exportieren Sie die Liste der Interessenten und zeigen Sie die Zusammenfassung der KI-Personen in [!DNL Marketo Optimizer] Prime- und Ultimate-Instanzen an. [Weitere Informationen](prospects.md#review-prospect-context-and-export-the-list).
* Überprüfen und validieren Sie generierte E-Mails potenzieller Kundinnen und Kunden aus der Aufgabenwarteschlange und antworten Sie während eines ausgehenden Workflows mit Agentenvorschlägen. [Weitere Informationen](tasks.md).

## 09-08-2026

Diese Version umfasst:

* Legen Sie Ihren eigenen E-Mail-Zeichnungsstil einmal in den Profileinstellungen fest, und jede generierte E-Mail folgt ihm. [Weitere Informationen](profile-settings.md#email-drafting-context).
* Generieren Sie eine zielbasierte oder benutzerdefinierte Besprechungsvorbereitung auf der Seite eines potenziellen Kunden auf einer neuen Registerkarte für Besprechungsforschung . [Weitere Informationen](prospects.md#generate-meeting-prep).
* Administratoren können einen ausgehenden Workflow einem Teamkollegen zuweisen und die Workflow-Einstellungen auf ihre Standardeinstellungen zurücksetzen. [Weitere Informationen](outbound-workflows.md#create-an-outbound-workflow).
* Beim Importieren von potenziellen Kunden aus einer CSV-Datei benutzerdefinierte Felder zuordnen und diese Werte in generierten E-Mails verwenden. [Weitere Informationen](prospects.md#build-your-prospect-list).
* Die generierten E-Mails verwenden alle zusätzlichen Daten potenzieller Kunden, die Sie importieren, und können nativ in der Sprache des potenziellen Kunden geschrieben werden. [Weitere Informationen](outbound-workflows.md#step-5-add-prospects-and-start-email-generation).
* Die ausgehende Leistung zeigt standardmäßig die Öffnungs- und Klickrate an, mit einem Umschalter für die Rohanzahl und für die Gesamtzahl der potenziellen Kunden auf Organisationsebene. [Weitere Informationen](performance.md).
* CRM-Synchronisierungsregeln aktualisieren den CRM-Status automatisch, wenn ein Interessent einen ausgehenden Workflow durchläuft. [Weitere Informationen](admin-settings.md#configure-crm-sync-rules).
* Stellen Sie KI-Chat-Fragen in Ihren [!DNL Marketo Qualifier]-, CRM-, [!DNL Marketo]- und [!DNL Marketo Optimizer]-Daten. [Weitere Informationen](ai-assistant.md#ask-ai-chat-across-your-connected-data).

## 08-17-2026

[!DNL Marketo Qualifier] ist jetzt als eigenständige App verfügbar. Es unterstützt [!DNL Marketo Engage] und [!DNL Marketo Optimizer].

Diese Version umfasst:

* Priorisierung von Interessenten und Konten mit KI-generierten Aktivitätszusammenfassungen und signalbasierter Bewertung. [Weitere Informationen](prospects.md#review-prospect-details) zu Interessenten oder [Konten](accounts.md#account-insights).
* Zielgesteuerte ausgehende Workflows mit von KI vorgeschlagenen Kadenzen und entworfenen E-Mails. [Weitere Informationen](outbound-workflows.md).
* Eine einheitliche Aufgabenwarteschlange für Telefonanrufe, LinkedInMails und E-Mail-Überprüfungen. [Weitere Informationen](tasks.md).
* Automatische Besprechungsbuchung über Kalenderintegration. [Weitere Informationen](outbound-workflows.md#meeting-booking).
* Ein Wissenszentrum für die Einführung von KI-Outreach in eigenen Playbook-Materialien. [Weitere Informationen](admin-settings.md#knowledge-center).
* KI-Chat für Fragen in natürlicher Sprache, die auf CRM-, Interaktions- und Wissenscenter-Daten basieren. [Weitere Informationen](ai-assistant.md).
* E-Mail- und Besprechungsbuchungs-Leistungsberichte. [Weitere Informationen](performance.md).
* Browser- und E-Mail-Plug-ins für den Zugriff innerhalb Ihres CRM oder Outlook. [Weitere Informationen](admin-settings.md#crm-mcp-and-the-embedded-plugin).
* Unterstützung für Salesforce- und Microsoft Dynamics 365-Integrationen. [Weitere Informationen](integrations.md).
