---
title: Admin-Einstellungen
description: Erfahren Sie, wie Sie CRM-Felder, Aktivitätssynchronisierung, E-Mail-Opt-out und andere [!DNL Adobe Marketo Qualifier] Administrationseinstellungen verwalten.
feature: Agentic AI, Sales Insights, Account Journeys
role: Admin
internal-label: Administration
autotag-review: '2026-10-08T17:58:28.029Z'
TQID: 'https://experienceleague.adobe.com/2eccZWj1XY7qP20n6GcnBe6PZwNkp0ALhZfOhljwZF8'
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: f8f8b877-7295-5853-989f-e21f73bc94c4
    internal-label: Administration
  - id: ace0d1fc-8e69-4e6a-a442-37fc40985eea
    internal-label: Account Qualification Agent
subfeature_v2:
  - id: bdb3c167-3513-52b9-948f-cab8397ca360
    internal-label: Knowledge center
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: d869dc2cd17714a4ce23c39c625cb70dbbe00036
workflow-type: tm+mt
source-wordcount: '1565'
ht-degree: 0%
---

# Admin-Einstellungen

Verwenden Sie **[!UICONTROL Admin-Einstellungen]**, um CRM-Integrationen zu konfigurieren, das Wissenscenter zu verwalten und E-Mail-Opt-outs zu konfigurieren.

Um die Seite Administration zu öffnen, wählen Sie **[!UICONTROL Administration]** > **[!UICONTROL Admin-Einstellungen]** im linken Navigationsbereich aus.

Landingpage für ![Admin-Einstellungen mit dem verbundenen Salesforce CRM und der Feldzuordnung](assets/admin-settings-default.png){width="800" zoomable="yes"}

[!DNL Adobe Marketo Qualifier] Verbindung zu Salesforce oder Microsoft Dynamics 365 hergestellt. Durch diese Verbindung erhält die Account Qualification Agent (AQA) eine konsistente Ansicht von Leads, Konten, Kontakten, Aktivitäten und Eigentümern. Marketo Qualifier kann auch Outreach-Aktivitäten und den Opt-out-Status zurück in das CRM schreiben und Outreach-Aktivitäten mit Marketo synchronisieren.

Die CRM-Verbindungen, die Feldzuordnung und die Aktivitätssynchronisierung konfigurieren Sie unter **[!UICONTROL Administration]** > **[!UICONTROL Admin-Einstellungen]** > **[!UICONTROL CRM-Verbindungen]**. Standardbenutzer können die konfigurierten CRM-Daten und -Filter verwenden, diese Einstellungen jedoch nicht ändern. Informationen zum ersten Verbinden eines CRM-Systems finden Sie unter [Erste Schritte](getting-started.md#connect-your-crm).

>[!IMPORTANT]
>
>Für den Zugriff auf **[!UICONTROL Admin-Einstellungen]** ist eine Mitgliedschaft sowohl in den `Marketo Qualifier`- als auch in den `Marketo Qualifier Admins` Benutzergruppen erforderlich.

## CRM MCP und das eingebettete Plug-in

Marketo Qualifier arbeitet auf folgende Weise mit Ihrem CRM-System:

* **CRM-MCP-Abfragen**: Die Live-CRM-Daten von Account Qualification Agent werden abgefragt, damit Antworten und Einblicke den aktuellen Status Ihrer Datensätze widerspiegeln.
* **Eingebettetes Plug-in**: Das CRM-Plug-in zeigt [!DNL Marketo Sales Insights] (MSI)-Einblicke und agentische Daten in Ihrem CRM an. Verwenden Sie das Plug-in, um [!DNL Marketo Qualifier] einen Interessenten hinzuzufügen. Informationen zum Einrichten der Installation und Salesforce-Aktion finden Sie unter [Einrichten des CRM-Plug-ins](crm-plugin-setup.md).
* **Aktivitätssynchronisierung**: Wenn ein Administrator die **[!UICONTROL Aktivitätssynchronisierung]** aktiviert, werden die Outreach-Aktivitäten mit dem CRM und Marketo synchronisiert.

### Priorisieren von Leads im CRM-Plug-in

Das CRM-Plug-in bietet eine standardmäßige Startseite, in der Vertreter Leads priorisieren können, ohne das CRM verlassen zu müssen. Die verfügbaren Registerkarten organisieren die Arbeit nach Quelle und Zweck:

* **[!UICONTROL Beste Wetten]** - Lead-Empfehlungen, die einsatzbereit sind.
* **[!UICONTROL Meine Beobachtungsliste]** - Leads, die Sie nachverfolgen.
* **[!UICONTROL Web-Aktivität]** - Letzte Site-Besuche bekannter Leads.
* **[!UICONTROL Anonyme Web-Aktivität]** - Besuche von nicht identifizierten Besuchern.
* **[!UICONTROL Meine E-Mail]** - Mit Ihren Leads verknüpfte E-Mail-Interaktion.
* **[!UICONTROL Webinar]** - Registrierung und Teilnahme an Webinaren.

Jeder Lead kann eine [!DNL Marketo]-E-Mail-Vorschau, einen Link zu den Lead-Details und LinkedIn-Recherche enthalten. Die Registerkarten und Daten, auf die Sie zugreifen können, hängen von Ihrer CRM-Plug-in-Konfiguration ab.

## CRM-Zugriffsbereich

Marketo Qualifier liest Benutzer, Kontakte, Besitzerzuordnungen, Leads, Konten, Chancen und Aktivitäten aus dem CRM. Es werden nur protokollierte Outreach-Aktivitäten und der Opt-out-Status in das CRM geschrieben und Outreach-Aktivitäten werden mit Marketo synchronisiert. Ihr CRM-Administrator bereitet den API-Zugriff in Salesforce oder Dynamics vor. Ein Marketo Qualifier-Administrator verbindet dann das CRM, ordnet eingehende Felder zu und entscheidet, ob die Aktivitäten synchronisiert werden sollen.

>[!NOTE]
>
>Die Schritte zur Anmeldung in [Erste Schritte](getting-started.md#connect-your-crm) beschreiben den Lesezugriff auf CRM-Objekte. Um den entsprechenden für Ihre CRM-Konfiguration erforderlichen Schreibzugriff zu gewähren, wenden Sie sich an Ihren CRM-Administrator, wenn Sie die Aktivitätssynchronisierung oder das Opt-out-Writeback aktivieren.

## CRM-Felder zuordnen (eingehende Zuordnung)

Nachdem das CRM verbunden ist, wählen Sie **[!UICONTROL Verwalten]** für die Verbindung und öffnen Sie **[!UICONTROL Eingehende Zuordnung]**. Eingehende Zuordnungen steuern, welche CRM-Felder Marketo Qualifier in die Anwendung holt.

1. **[!UICONTROL Abschnitt hinzufügen]** auswählen.
1. Geben Sie einen Namen und eine Beschreibung für den Abschnitt ein.
1. Einen Entitätstyp auswählen. Standardmäßig wählt das System **[!UICONTROL potenzielle Kunden]** aus. **[!UICONTROL Kontakte]**, **[!UICONTROL Konten]** und **[!UICONTROL Opportunities]** sind ebenfalls verfügbar.
1. Wählen Sie die Felder aus, um CRM-Felder zu importieren.

   Jede Feldzeile zeigt ihren **[!UICONTROL Anzeigenamen]**, **[!UICONTROL Feldnamen]** und **[!UICONTROL Datentyp]** an.

1. **[!UICONTROL Filterbar]** für jedes Feld eines Interessenten, Kontakts, Kontos oder einer Opportunity aktivieren, das bzw. die Sie als Filter in der Liste **[!UICONTROL Interessenten]** und im [ausgehenden Workflow-Targeting](outbound-workflows.md#step-2-configure-targeting-filters) verfügbar machen möchten.

   Zu den unterstützten Typen gehören Felder, die mit einem anderen CRM-Datensatz verknüpft sind: Inhaber, Kampagne oder übergeordnetes Konto oder numerische Felder, wie z. B. „Nein“. der Mitarbeiter. Ein Feld kann gefiltert werden, wenn sein Datentyp eine Filterung unterstützt oder wenn es bereits in einem anderen Abschnitt verwendet wird.

1. Zeigen Sie eine Vorschau des Abschnitts an und wählen Sie **[!UICONTROL Hinzufügen]**.

Zugeordnete Felder werden in den entsprechenden Bereichen von Marketo Qualifier angezeigt:

* Die Felder für potenzielle Kunden werden auf der Registerkarte **[!UICONTROL Person]** angezeigt.
* Zugeordnete Kontaktfelder können als Spalten in der Liste **[!UICONTROL Leads]** angezeigt werden. Filterbare Kontakt- und Kontofelder sind auch als Lead-Filter verfügbar und verwenden dieselbe Einrichtung wie die Liste **[!UICONTROL Kontakte]**.
* Kontofelder werden auf der Registerkarte **[!UICONTROL Konto]** angezeigt. Gestalten Sie in einem Abschnitt mit dem Entitätstyp **[!UICONTROL Konten]** Felder filterbar, damit die Vertreter Kontakte nach den Attributen ihres zugehörigen Kontos filtern können, z. B. Branche, Region oder Kontotyp.
* Die Opportunity-Felder erscheinen im Abschnitt **[!UICONTROL Opportunity-Konto]**. Filterbare Opportunity-Felder werden auch in **[!UICONTROL Meine Opportunity-Kontakte]** als eigene Spalten mit Kennzeichnungen wie **[!UICONTROL Phase (Opportunity)]** angezeigt, um sie von Kontaktfeldern zu unterscheiden.

Felder, die mit einem anderen CRM-Datensatz verknüpft sind, zeigen den Namen des verknüpften Datensatzes in Interessentenlisten, auf Interessentenseiten und in E-Mail-Personalisierungs-Token an.

Die Filterung von Kontofeldern ist für Salesforce und Microsoft Dynamics 365 verfügbar. Repräsentanten können filterbare Konto-, Kontakt- und Opportunity-Felder kombinieren, um Kontakte zu finden und Kriterien für die Zielgruppenbestimmung ausgehender Workflows zu definieren.

## Aktivitätssynchronisierung konfigurieren (ausgehende Zuordnung)

Aktivitätssynchronisierung schreibt E-Mail-Aktivitäten und die Verkaufs-Nachverfolgung aus ausgehenden Workflows an die entsprechende Person in [!DNL Marketo Engage]. Neben der Nachverfolgung der E-Mail-Interaktion werden **[!UICONTROL gebuchte Verkaufstreffen]**, **[!UICONTROL Sales LinkedIn-Aktivität]** und **[!UICONTROL Verkaufstelefonanrufe]** aufgezeichnet, wenn Mitarbeiter diese Aufgaben abschließen.

Zu den Aktivitäten gehören der Name des ausgehenden Workflows, der Vertreter und Details zu Besprechungen oder Aufgaben. Marketing-Experten können sie in Smart Lists, Kampagnen, Bewertungen und Berichten verwenden. Sie werden automatisch im Hintergrund aufgezeichnet und sind in Nordamerika, EMEA und Australien verfügbar. Aktivitätsdetails und ein Beispiel für eine Smart-Liste finden Sie unter [Aktivitätssynchronisierung konfigurieren](integrations.md#configure-activity-sync-outbound-mapping).

1. Wählen Sie unter **[!UICONTROL CRM-Verbindungen]** die Option **[!UICONTROL Verwalten]** für das verbundene CRM.
1. **[!UICONTROL Ausgehende Zuordnung]** öffnen.
1. Aktivieren Sie **[!UICONTROL Aktivitätssynchronisierung]**, um Marketo Qualifier-Outreach-Aktivitäten wieder mit dem CRM und Marketo zu synchronisieren.

Wenn die Aktivitätssynchronisierung deaktiviert ist, verwendet Marketo Qualifier weiterhin eingehende CRM-Daten, synchronisiert jedoch keine Outreach-Aktivitäten mit Ihrem CRM oder Marketo.

## Konfigurieren von CRM-Synchronisierungsregeln

Marketo Qualifier kann Lead-Statusaktualisierungen automatisch zurück in Salesforce und Microsoft Dynamics schreiben, wenn ein potenzieller Kunde einen ausgehenden Workflow durchläuft, sodass er das CRM-System nicht mehr manuell aktualisiert.

### Funktionsweise von CRM-Synchronisierungsregeln

Eine Aktualisierung kann den Datensatz **[!UICONTROL Lead]**, **[!UICONTROL Kontakt]**, **[!UICONTROL Konto]** oder **[!UICONTROL Opportunity]** als Ziel haben, nicht nur den Lead.

Aktualisierungen werden in diesen ausgehenden Workflow-Momenten ausgelöst:

* Zu einem Workflow, einer Antwort oder einer gebuchten Besprechung hinzugefügt
* Von einem Mitarbeiter entfernt oder Workflow ohne Antwort abgeschlossen
* Abgemeldet oder E-Mail gebounct

Feldwerte können mit dynamischen Token personalisiert werden, sodass die CRM-Aktualisierung den tatsächlichen Journey des potenziellen Kunden und nicht einen statischen Wert widerspiegelt. Token enthalten Details wie den Namen des Vertreters, den Namen des ausgehenden Workflows sowie Datum und Uhrzeit der Besprechung.

Es werden nur CRM-kompatible Werte geschrieben. Ein fehlgeschlagenes Feld blockiert die anderen nicht und temporäre Probleme werden automatisch wiederholt. Jedes Update wird verfolgt, sodass Sie sehen können, was synchronisiert wurde und was Aufmerksamkeit erfordert.

### Einrichten von CRM-Synchronisierungsregeln

So richten Sie CRM-Synchronisierungsregeln ein:

1. Erweitern Sie in der linken Navigation **[!UICONTROL Administration]** und wählen Sie **[!UICONTROL Admin-Einstellungen]** > **[!UICONTROL CRM-Verbindungen]**.
1. Wählen Sie **[!UICONTROL Verwalten]** für das verbundene CRM und anschließend **[!UICONTROL Regeln synchronisieren]**.
1. Wählen Sie die Ziel-CRM-Entität und -Felder aus, ordnen Sie sie den obigen Workflow-Momenten zu und aktivieren Sie den Umschalter.

Wenn CRM-Synchronisierungsregeln konfiguriert sind, sehen Vertriebs-Teams einen genauen, aktuellen Status für Leads, Kontakte, Konten und Opportunities, wodurch Datenverzögerungen und manuelle Arbeit reduziert werden.

## Erstellen eines Playbooks für Wissenszentren {#knowledge-center}

Das **[!UICONTROL Knowledge Center]** bietet der Account Qualification Agent (AQA) Zugriff auf Ihre Vertriebsmaterialien. Marketo Qualifier verwendet diese Materialien, um Studien, Einblicke in Qualifizierungen und Maßnahmen zu generieren, die widerspiegeln, wie Ihr Unternehmen verkauft. Nur Administratoren können das Playbook erstellen und verwalten.

![Wissenszentrum](assets/knowledge-center.png){width="800" zoomable="yes"}

1. Erweitern Sie in der linken Navigation **[!UICONTROL Administration]**, wählen Sie **[!UICONTROL Admin-Einstellungen]** und wählen Sie **[!UICONTROL Wissenszentrum]**.
1. Legen Sie den **[!UICONTROL Firmennamen]** und die **[!UICONTROL Unternehmens-URL]** fest, die Marketo Qualifier verwendet, um Ihr Unternehmen zu durchsuchen und E-Mails zu entwerfen.
1. Laden Sie Vertriebsmitteilungen, ideale Kundenprofile (ICPs), Positionierungsleitfäden und anderes Vertriebsmaterial im PDF-, PPTX- oder DOCX-Format hoch.
1. **[!UICONTROL Playbook erstellen]** auswählen.

Auf der Seite wird der Status des zuletzt erstellten Playbooks angezeigt und die nächste Aktion nach dem Hochladen von Inhalten bereitgestellt. Um den neuesten Status nach einem Build abzurufen, wählen Sie **[!UICONTROL Aktualisieren]**.

Jedes hochgeladene Dokument zeigt auch seinen Verarbeitungsstatus an, z. B. **[!UICONTROL Bereit]** und den Zeitpunkt der letzten Aktualisierung.

>[!NOTE]
>
>Die Verarbeitung eines Playbooks kann bis zu 24 Stunden dauern.

Wenn das Playbook fertig ist, können Vertreter es an zwei Stellen verwenden:

* **Ausgehende E-Mail-Eingabeaufforderungen**: Benennen Sie in einer Touchpoint-Eingabeaufforderung das Dokument und beschreiben Sie den zu verwendenden Kontext. Geben Sie beispielsweise `Use the ABC positioning guide from the Knowledge Center and focus on the security value proposition` ein. Siehe [Konfigurieren von Touchpoints](outbound-workflows.md#step-3-generate-and-review-touchpoints).
* **KI-Chat**: Wenden Sie sich in Ihrer Frage an das Knowledge Center. Geben Sie beispielsweise `From the Knowledge Center, help me position the security solution for ABC Corp before tomorrow's call` ein. Siehe [KI-Chat](ai-assistant.md).

In beiden Fällen spiegelt der generierte Inhalt die Botschaft in Ihrem Playbook wider und nicht die allgemeine Forschung.

## Konfigurieren des globalen E-Mail-Opt-outs

1. Erweitern Sie in der linken Navigation **[!UICONTROL Administration]** und wählen Sie **[!UICONTROL Admin-Einstellungen]**.
1. Select **[!UICONTROL E-Mail-Einstellungen]** unter **[!UICONTROL Konformität]**.
1. Um eine Fußzeile zur Abmeldung an ausgehende E-Mails anzuhängen, aktivieren Sie **[!UICONTROL Ausschluss-Link in jede E-Mail einschließen]**.
1. Geben Sie in der **[!UICONTROL Opt-out-Nachrichtenvorlage]** den Fußzeilentext ein. Schließen Sie das Token `{opt_out_link}` ein, in dem der Abmelde-Link angezeigt wird.

Die Einstellungen werden automatisch gespeichert.

Wenn ein Interessent den Link auswählt, sendet Marketo Qualifier keine E-Mails mehr an diesen Interessenten und synchronisiert den Opt-out-Status mit dem verbundenen CRM. Marketo Qualifier erkennt Opt-out-Anfragen in der E-Mail-Antwort eines Interessenten, wie z. B. „Bitte hören Sie auf, mir eine E-Mail zu senden“ oder „Abmelden“, und markiert den Interessenten als Opt-out. Es gelten derselbe **[!UICONTROL Opt-out]**-Status und dasselbe Abzeichen, und es werden keine weiteren Touchpoints gesendet. Es ist keine zusätzliche Einrichtung erforderlich. Antworten, bei denen nicht eindeutig um einen Stopp gebeten wird, wie beispielsweise „Jetzt nicht“, werden nicht als Opt-outs behandelt. Siehe [Opt-out-Anfragen in Antworten](outbound-workflows.md#opt-out-requests-in-replies).

## Referenz: Beispiel-API-Parameter

Ihr CRM-Team kann diese Beispiele verwenden, um zu bestätigen, dass der Lesezugriff die erwarteten Lead-Felder zurückgibt.

### Dynamics OData-Beispiel

```text
$select=fullname,_ownerid_value,leadid,emailaddress1,jobtitle,statuscode,createdon,modifiedon,statecode
$filter=_ownerid_value eq '<crmUserId>' [AND additional filters]
$expand=Lead_ActivityPointers(...),parentaccountid(...)
$orderby=modifiedon desc
```

### Salesforce SOQL-Beispiel

```sql
SELECT Id, Salutation, FirstName, LastName, Name, Title, Company, Email,
  LeadSource, Status, OwnerId, LastModifiedDate, LastActivityDate, CreatedDate,
  (SELECT Id, Subject, ActivityDate, Status FROM Tasks ORDER BY ActivityDate DESC LIMIT 1),
  (SELECT Id, Subject, ActivityDateTime FROM Events ORDER BY ActivityDateTime DESC LIMIT 1)
FROM Lead
WHERE OwnerId = '<crmUserId>' AND IsDeleted = false
ORDER BY LastModifiedDate DESC
```

>[!MORELIKETHIS]
>
>* [Erste Schritte](getting-started.md)
>* [Interessenten](prospects.md)
