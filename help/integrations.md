---
title: Integrationen verwalten
description: Erfahren Sie, wie Sie in Adobe Marketo Qualifier eine Verbindung zu Outlook herstellen, CRM-Verbindungen verwalten, eingehende Felder zuordnen, Aktivitäten synchronisieren und das globale E-Mail-Opt-out konfigurieren.
feature: Agentic AI, Sales Insights, Account Journeys
role: User, Admin
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: da701e37-3227-4187-b68a-914277252a79
    internal-label: Integrations
  - id: f8f8b877-7295-5853-989f-e21f73bc94c4
    internal-label: Administration
subfeature_v2:
  - id: d2fe5f36-5653-5902-937c-9d3026104284
    internal-label: CRM integrations
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: df401a2a-327d-468c-a5e4-b7b7ccd071a0
    internal-label: Data integration
source-git-commit: f8c7c9fa4c2f55360bf4521a3dc6b901af985ac0
workflow-type: tm+mt
source-wordcount: '1770'
ht-degree: 0%
---

# Integrationen

Outlook verbinden, um E-Mails zu senden, Antworten von Interessenten zu erkennen und Meetings zu planen. Um Leads, Kontakte, Konten, Opportunities, Aktivitäten und Eigentümer für Account Qualification Agent (AQA) und ausgehende Workflows verfügbar zu machen, können Sie Adobe Marketo Qualifier auch mit Salesforce oder Microsoft Dynamics 365 verbinden. Marketo Qualifier liest CRM-Daten, kann Outreach-Aktivitäten und den Opt-out-Status zurück in das CRM schreiben und kann Outreach-Aktivitäten mit Marketo synchronisieren. Andernfalls werden CRM-Datensätze nicht geändert.

In diesem Artikel wird erläutert, wie Sie Outlook verbinden, eine CRM-Verbindung verwalten, Felder zuordnen, Aktivitäten synchronisieren und E-Mail-Opt-outs konfigurieren. Informationen zum ersten Verbinden eines CRM-Systems finden Sie unter [Erste Schritte](getting-started.md#connect-your-crm).

Um Marketo Qualifier-Einblicke und -Aktionen in Salesforce oder Microsoft Dynamics 365 verfügbar zu machen, lesen Sie [Einrichten des CRM-Plug-ins](crm-plugin-setup.md).

>[!IMPORTANT]
>
>Die Outlook-Verbindung erfolgt pro Vertreter. Die CRM- und Compliance-Einstellungen, die weiter unten in diesem Artikel beschrieben werden, gelten für die gesamte Organisation. Um auf diese organisationsweiten Einstellungen zuzugreifen, müssen Sie den Benutzergruppen `Marketo Qualifier` und `Marketo Qualifier Admins` angehören. Standardbenutzer können die konfigurierten CRM-Daten und -Filter verwenden, aber die Einstellungen nicht ändern.

## Outlook verbinden

Jeder Mitarbeiter verbindet sein eigenes Outlook-Konto:

1. **[!UICONTROL Outlook verbinden]** auswählen.
1. Melden Sie sich mit Ihrem Microsoft-Konto an.
1. Überprüfen und genehmigen Sie den angeforderten Zugriff.

Mit der -Verbindung kann Marketo Qualifier über Ihr Postfach senden, erkennen, wann ein Interessent antwortet, und Meetings in Ihrem Kalender planen.

Wenn Sie eine Verbindung herstellen, genehmigen Sie den Zugriff, der Marketo Qualifier Folgendes ermöglicht:

* Antworten von Interessenten erkennen.
* Erstellen und Senden von E-Mails in Ihrem Namen.
* Verwenden Sie Ihren Kalender, um Besprechungen zu planen.
* Zeitzone und Arbeitszeit des Postfachs für die Planung lesen
* Automatisch angemeldet bleiben, damit diese Funktionen weiterhin funktionieren, ohne dass Sie sich erneut anmelden müssen.

### Outlook-Genehmigungen (falls erforderlich)

Standardmäßig ist keine Administratoraktion erforderlich. Jeder Vertreter genehmigt den Zugriff für sich selbst, wenn er Outlook verbindet.

Wenn Ihr Unternehmen das Benutzereinverständnis für Drittanbieter-Apps in Microsoft 365 oder Microsoft Entra deaktiviert hat, muss ein Microsoft 365- oder Entra-Administrator Marketo Qualifier einmal für das gesamte Unternehmen genehmigen. Der Administrator schließt diese Genehmigung ab, bevor die Mitarbeiter ihre Outlook-Konten verbinden. Nach der unternehmensweiten Genehmigung kann jeder Mitarbeiter eine Verbindung zu seinem Konto herstellen.

### So verarbeitet Marketo Qualifier Ihre Postfachdaten

Marketo Qualifier liest nur Antworten auf gesendete E-Mails, nicht den Rest Ihres Posteingangs. Er speichert keine eingehenden Anhänge oder E-Mails außerhalb eines aktiven Engagements. Gespeicherte Anmeldedaten werden verschlüsselt.

## CRM-Einstellungen öffnen

Erweitern Sie in der linken Navigation **[!UICONTROL Administration]** und wählen Sie **[!UICONTROL Admin-Einstellungen]**. Die Einstellungen sind in zwei Gruppen unterteilt:

| Gruppe | Elemente |
| --- | --- |
| **[!UICONTROL Integrationen]** | **[!UICONTROL CRM-Verbindungen]**, **[!UICONTROL Wissenszentrum]** |
| **[!UICONTROL Compliance]** | **[!UICONTROL E-Mail-Einstellungen]** |

Für das Wissenszentrum, siehe [Erstellen eines Wissenscenter-Playbooks](admin-settings.md#knowledge-center).

## CRM-Verbindungen verwalten

**[!UICONTROL CRM-Verbindungen auswählen]**. Die Seite enthält Karten für **[!UICONTROL Salesforce]** und **[!UICONTROL Microsoft]** (Microsoft Dynamics 365). Jede Karte zeigt einen der folgenden Status an:

| Status | Bedeutung |
| --- | --- |
| **[!UICONTROL Verbunden]** | Die Verbindung ist aktiv und authentifiziert. |
| **[!UICONTROL Nicht aktiv]** | Für dieses CRM ist keine Verbindung konfiguriert. |
| **[!UICONTROL Erforderliche Berechtigungen]** | Die Verbindung ist authentifiziert, aber erforderliche Bereiche fehlen. Die Karte listet die fehlenden Bereiche auf. |

>[!NOTE]
>
>Es kann immer nur ein CRM aktiv sein. Wenn ein CRM verbunden ist, ist die andere Karte deaktiviert. Trennen Sie das aktive CRM, bevor Sie ein anderes verbinden.

Eine nicht konfigurierte Karte zeigt **[!UICONTROL Verbinden]**. Eine konfigurierte Karte zeigt **[!UICONTROL Verwalten]** und ein Menü **[!UICONTROL Mehr]** mit **[!UICONTROL Konfiguration bearbeiten]** und **[!UICONTROL Trennen]**.

### Verbinden oder Bearbeiten einer Verbindung

1. Um eine Verbindung zu erstellen, wählen Sie **[!UICONTROL Verbinden]** auf der CRM-Karte aus. Um eine vorhandene Verbindung zu aktualisieren, wählen Sie **[!UICONTROL Mehr]** > **[!UICONTROL Konfiguration bearbeiten]**.
1. Geben Sie die Anmeldedaten von Ihrem CRM-Administrator ein.

   >[!BEGINTABS]

   >[!TAB Salesforce]

   Geben Sie die **[!UICONTROL Client-ID (Consumer Key)]**, die **[!UICONTROL Instanz-URL]** und das **[!UICONTROL Client-Geheimnis]** ein. Verwenden Sie das URL-Formular der kanonischen Instanz `https://{{mydomain}}.my.salesforce.com`.

   ![Salesforce-Anmeldeinformationen](assets/crm-salesforce-config.png){width="800" zoomable="yes"}

   >[!TAB Microsoft Dynamics]

   Geben Sie die **[!UICONTROL Client-ID (Consumer Key)]**, die **[!UICONTROL Mandanten-ID]**, die **[!UICONTROL Microsoft Dynamics-Instanz-URL]** und das **[!UICONTROL Client-Geheimnis]** ein. Verwenden Sie das URL-Formular der kanonischen Instanz `https://{{mydomain}}.crm.dynamics.com`.

   >[!ENDTABS]

1. Wählen Sie **[!UICONTROL Verbinden]** aus (oder **[!UICONTROL Speichern]** beim Bearbeiten).

Wenn Marketo Qualifier die Anmeldeinformationen ablehnt, identifiziert es die Ursache, z. B. ungültige oder abgelaufene Anmeldeinformationen, fehlende Berechtigungen oder einen nicht erkannten Dynamics-Mandanten. Korrigieren Sie den Wert und versuchen Sie es erneut.

>[!IMPORTANT]
>
>Senden Sie keine Kundengeheimnisse per E-Mail. Verwenden Sie den genehmigten sicheren Kanal Ihres Unternehmens, um Anmeldeinformationen mit Personen zu teilen, die sie in Marketo Qualifier eingeben.

### Verbindung trennen

1. Wählen Sie auf der Karte Verbundenes CRM die Option **[!UICONTROL Mehr]** > **[!UICONTROL Verbindung trennen]** aus.
1. Überprüfen Sie die Warnung. Wählen Sie zur Bestätigung **[!UICONTROL Verbindung trennen]** aus.

>[!WARNING]
>
>Wenn Sie die Verbindung zu einem CRM trennen, werden ausgehende Workflows für alle Interessenten in Ihrem Unternehmen angehalten und es werden keine neuen Interessenten mit Ihrem CRM synchronisiert, bis Sie die Verbindung wiederherstellen.

## CRM-Felder zuordnen (eingehende Zuordnung) {#map-crm-fields-inbound-mapping}

Eingehende Zuordnungen steuern, welche CRM-Felder Marketo Qualifier importiert und wo sie angezeigt werden. Felder werden in Abschnitte gruppiert und jeder Abschnitt gehört zu einem Entitätstyp.

![Eingehende Zuordnung](assets/crm-conn-salesforce.png){width="800" zoomable="yes"}

1. Wählen Sie auf der verbundenen CRM-Karte **[!UICONTROL Verwalten]** aus.
1. Wählen Sie auf der Registerkarte **[!UICONTROL Eingehende Zuordnung]** die Option **[!UICONTROL Abschnitt hinzufügen]**.

   ![Abschnitt hinzufügen](assets/crm-add-section.png){width="800" zoomable="yes"}

1. Wählen Sie im Schritt **Abschnitt auswählen** den Entitätstyp aus und klicken Sie dann auf **[!UICONTROL Weiter]**:

   | Entität | Wo die zugehörigen Felder angezeigt werden |
   | --- | --- |
   | **[!UICONTROL Interessenten]** | Die Registerkarte **[!UICONTROL Person]** eines Interessenten. |
   | **[!UICONTROL Kontakte]** | Der Kontaktdatensatz. Zugeordnete Kontaktfelder können auch als Spalten in der Liste **[!UICONTROL Leads]** angezeigt werden. |
   | **[!UICONTROL Konten]** | Die Registerkarte **[!UICONTROL Konto]**. Siehe [Konten](accounts.md). |
   | **[!UICONTROL Opportunities]** | Die Opportunity-Details des Kontos. |

1. Geben Sie einen **[!UICONTROL Abschnittsnamen]** und eine optionale **[!UICONTROL Beschreibung]** ein. Wählen Sie dann **[!UICONTROL Weiter]** aus.
1. Suchen Sie im Schritt **[!UICONTROL Feld hinzufügen]** nach CRM-Feldern und wählen Sie diese aus, um sie zu importieren. Wählen Sie dann **[!UICONTROL Weiter]** aus, um fortzufahren. Jedes Feld zeigt seinen **[!UICONTROL Anzeigenamen]**, **[!UICONTROL Feldnamen]** und **[!UICONTROL Datentyp]** an.
1. Für die Abschnitte **[!UICONTROL Interessenten]**, **[!UICONTROL Kontakte]**, **[!UICONTROL Konten]** und **[!UICONTROL Opportunities]** aktivieren Sie **[!UICONTROL Filternfähig]** für jedes Feld, das Repräsentanten in der Liste [Interessenten](prospects.md#filter-and-find-prospects) oder beim [Outbound-Workflow-Targeting benötigen](outbound-workflows.md#step-2-configure-targeting-filters).

   Zu den unterstützten Typen gehören Felder, die mit einem anderen CRM-Datensatz verknüpft sind, z. B. „Inhaber“, „Erstellt von“, „Kampagne“ oder „Übergeordnetes Konto“, und Zahlenfelder, z. B. „Nein“. der Mitarbeiter. Ein Feld kann nicht als filterbar festgelegt werden, wenn sein Datentyp keine Filterung unterstützt oder wenn es bereits in einem anderen Abschnitt verwendet wird.

   Mit filterbaren Kontofeldern können Kundenbetreuer Kontakte nach den Attributen ihres jeweiligen Kontos filtern, z. B. Branche, Region oder Kontotyp. Sie können Konto-, Kontakt- und Opportunity-Filter kombinieren, um zu definieren, welche Kontakte für einen ausgehenden Workflow infrage kommen. Die Filterung von Kontofeldern ist für Salesforce und Microsoft Dynamics 365 verfügbar.

   Filterbare Kontakt- und Kontofelder sind auch in der Liste **[!UICONTROL Leads]** verfügbar. Vertreter können diese Felder mit Lead-Filtern kombinieren, um Leads anhand von Details ihres verknüpften Kontakts und Kontos zu finden. Dieselben Feldzuordnungen unterstützen sowohl die Lead- als auch die Kontaktliste.

   In **[!UICONTROL Meine Opportunity-Kontakte]** werden filterbare Opportunity-Felder als separate Spalten mit Bezeichnungen wie **[!UICONTROL Phase (Opportunity)]** angezeigt. Das Suffix unterscheidet Opportunity-Attribute von Feldern des zugehörigen Kontakts.

1. Bestätigen Sie Ihre Auswahl im Schritt **[!UICONTROL Vorschau]** und wählen Sie **[!UICONTROL Hinzufügen]** aus.

Felder, die mit einem anderen CRM-Datensatz verknüpft sind, zeigen den Namen des verknüpften Datensatzes in Interessentenlisten, auf Seiten potenzieller Kunden und in CRM-Personalisierungs-Token in E-Mails an.

Um einen Abschnitt später zu ändern, wählen Sie **[!UICONTROL Bearbeiten]** auf der Abschnittskarte aus. Um einen Abschnitt zu entfernen, wählen Sie **[!UICONTROL Entfernen]** auf der Abschnittskarte aus. Um ein einzelnes Feld zu entfernen, wählen Sie die Löschaktion in der Zeile Feld aus. Bestätigen Sie jede Entfernung.

## Aktivitätssynchronisierung konfigurieren (ausgehende Zuordnung) {#configure-activity-sync-outbound-mapping}

Aktivitätssynchronisierung schreibt Marketo Qualifier-Outreach-Aktivitäten in Ihr CRM und [!DNL Marketo Engage]. Die Aktivitäten „Gesendet“, „Geöffnet“, „Klickt“ und „Antwort“ enthalten den Namen des ausgehenden Workflows. Gebuchte Meetings, LinkedInMails und Telefonanrufe aus ausgehenden Workflows werden ebenfalls im **[!UICONTROL Aktivitätsprotokoll]** der entsprechenden Person in Marketo Engage aufgezeichnet:

| Aktivität | Zeitpunkt der Aufzeichnung |
| --- | --- |
| **[!UICONTROL Sales Meeting gebucht]** | Ein potenzieller Kunde bucht ein Meeting über den Buchungslink eines Vertreters. |
| **[!UICONTROL Sales LinkedIn-Aktivität]** | Ein Mitarbeiter markiert den Abschluss einer LinkedInMail-Aufgabe. |
| **[!UICONTROL Telefonanruf beim Verkauf]** | Ein Mitarbeiter markiert den Abschluss einer Telefonanrufaufgabe. |

Zu diesen Verkaufsaktivitäten gehören der Name des ausgehenden Workflows, der Vertreter und Details wie die Besprechungszeit, der InMail-Inhalt oder Anrufnotizen. Sie werden automatisch im Hintergrund aufgezeichnet, ohne zusätzliche Maßnahmen für die Mitarbeiter, und sind in allen Produktionsregionen verfügbar: Nordamerika, EMEA und Australien.

Marketing-Experten können die Aktivitäten in Smart List-Triggern und -Filtern, Kampagnen, Bewertungen und Berichten verwenden. Verwenden Sie beispielsweise den Filter **[!UICONTROL Gebuchte Verkaufsbesprechung]**, um Personen zu finden, die in den letzten 30 Tagen eine Verkaufsbesprechung über einen bestimmten ausgehenden Workflow gebucht haben. Meeting-Aktivitäten haben auch einen **[!UICONTROL Trigger für Verkaufstreffen über Bücher]** und einen **[!UICONTROL Filter für nicht gebuchte Verkaufstreffen über Bücher]**.

So konfigurieren Sie die Aktivitätssynchronisierung:

1. Wählen Sie auf der verbundenen CRM-Karte **[!UICONTROL Verwalten]** aus.
1. Öffnen Sie die Registerkarte **[!UICONTROL Ausgehende Zuordnung]**.
1. **[!UICONTROL Aktivitätssynchronisierung aktivieren]**. Die Einstellung wird sofort gespeichert.

Wenn die Aktivitätssynchronisierung deaktiviert ist, verwendet Marketo Qualifier weiterhin eingehende CRM-Daten, synchronisiert jedoch keine Outreach-Aktivitäten mit dem CRM oder Marketo.

>[!NOTE]
>
>Für die Aktivitätssynchronisierung ist ein Schreibzugriff in Ihrem CRM erforderlich. Wenn die erforderliche Berechtigung fehlt, ist der Switch deaktiviert und Marketo Qualifier fordert Sie auf, sich an Ihren Administrator zu wenden. Wenden Sie sich an Ihren CRM-Administrator, um Schreibzugriff auf die Aktivität zu gewähren.

## Einrichten von Marketing-Highlights {#turn-on-marketo-engagement-filtering}

Mit den Marketing-Highlights können Mitarbeiter Interessenten anhand ihrer Live-[!DNL Marketo]-Interaktion suchen und priorisieren, z. B. Öffnungen und Klicks von E-Mails. Siehe [Filtern nach Marketing-Highlights](prospects.md#filter-by-marketing-highlights).

Fügen Sie den Flussschritt **[!UICONTROL An Marketo Qualifier senden]** einer Trigger- oder Batch-Smart-Kampagne in [!DNL Marketo Engage] hinzu, um qualifizierte Leads ohne zu konfigurierende Webhook- oder API-Anmeldeinformationen zu senden. Siehe [Einrichten von Marketing-Highlights](marketing-highlights-setup.md) für Voraussetzungen und Schritte.

Marketing-Highlights sind in allen Produktionsregionen verfügbar: Nordamerika, EMEA und Australien.

## Konfigurieren des globalen E-Mail-Opt-outs {#configure-global-email-opt-out}

Mit der Opt-out-Einstellung wird an jede ausgehende E-Mail eine Fußzeile zur Abmeldung angehängt. Standardbenutzer können sie für eine einzelne E-Mail nicht deaktivieren.

1. Erweitern Sie in der linken Navigation **[!UICONTROL Administration]** und wählen Sie **[!UICONTROL Admin-Einstellungen]**.
1. Wählen Sie **[!UICONTROL E-Mail-Einstellungen]** unter **[!UICONTROL Konformität]** aus.
1. **[!UICONTROL Ausschluss-Link in jede E-Mail einschließen]**.
1. Geben Sie in der **[!UICONTROL Opt-out-Nachrichtenvorlage]** den Fußzeilentext ein. Schließen Sie das Token `{opt_out_link}` ein, in dem der anklickbare Abmelde-Link angezeigt werden soll.

   Beispiel: `If you'd prefer not to receive these emails, you can {opt_out_link}.`

Einstellung und Vorlage werden automatisch gespeichert.

Wenn ein Interessent den Link auswählt, sendet Marketo Qualifier keine E-Mails mehr an diesen Interessenten und synchronisiert den Opt-out-Status mit dem verbundenen CRM. Marketo Qualifier erkennt auch die Löschanfragen in der E-Mail-Antwort eines Interessenten, z. B. „Bitte hören Sie auf, mir eine E-Mail zu senden“ oder „Abmelden“, und markiert den Interessenten automatisch als abgemeldet. Es gelten derselbe **[!UICONTROL Opt-out]**-Status und dasselbe Abzeichen, und es werden keine weiteren Touchpoints gesendet. Es ist keine zusätzliche Einrichtung erforderlich. Antworten, bei denen nicht eindeutig um einen Stopp gebeten wird, wie beispielsweise „Jetzt nicht“, werden nicht als Opt-outs behandelt. Siehe [Opt-out-Anfragen in Antworten](outbound-workflows.md#opt-out-requests-in-replies).

## CRM-Zugriffsbereich

Marketo Qualifier liest die erforderlichen CRM-Entitäten und schreibt nur einen definierten Datensatz zurück:

* **Lesen**: Benutzer, Kontakte, Besitzerzuordnungen, Leads, Konten, Chancen und Aktivitäten.
* **Schreiben** - Protokollierte Outreach-Aktivitäten (wenn [Aktivitätssynchronisierung](#configure-activity-sync-outbound-mapping) aktiviert ist) und Opt-out-Status.

Ihr CRM-Administrator bereitet den API-Zugriff in Salesforce oder Dynamics vor. Ein Marketo Qualifier-Administrator verbindet dann das CRM, ordnet eingehende Felder zu und entscheidet, ob die Aktivitäten synchronisiert werden sollen. Für die erstmalige Verbindung ist ein schreibgeschützter Zugriff erforderlich. Aktivitätssynchronisierung und Opt-out-Writeback erfordern den entsprechenden Schreibzugriff.

>[!MORELIKETHIS]
>
>* [Erste Schritte](getting-started.md)
>* [Konten](accounts.md)
