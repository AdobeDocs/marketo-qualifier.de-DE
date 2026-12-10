---
title: Profileinstellungen konfigurieren
description: Erfahren Sie, wie Sie Ihre E-Mail-Verbindung, Signatur und Kalenderverfügbarkeit in den Profileinstellungen von Adobe Marketo Qualifier konfigurieren.
feature: Agentic AI, Sales Insights, Account Journeys
role: User
TQID: 'https://experienceleague.adobe.com/YsrBduYA7jKhgxttexqMBBpgDIq23s6wUb4Wp6y6h3g'
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: f8c781b4-253f-436e-b9f1-a71172814e41
    internal-label: Profile Settings
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: beb7a3c1-66ab-4786-b879-7621375b3c40
    internal-label: Email marketing
source-git-commit: 92d32a16dfd0db17d152b5c50deea23c08e0c55f
workflow-type: tm+mt
source-wordcount: '475'
ht-degree: 2%
---

# Profileinstellungen

Erweitern Sie in der linken Navigation **[!UICONTROL Konfiguration]** und wählen Sie **[!UICONTROL Profileinstellungen]** aus. Verwenden Sie diese Einstellungen, um Ihre persönlichen Daten, E-Mail-Verbindung, Kalender und Chat-Verfügbarkeit zu verwalten.

![Landingpage für Profileinstellungen mit E-Mail-Verbindungen und Signatureinstellungen](assets/profile-settings-default.png){width="800" zoomable="yes"}

## E-Mail-Einstellungen

Richten Sie auf der Registerkarte **[!UICONTROL E-Mail-Einstellungen]** Ihre E-Mail-Verbindungen ein.

* **[!UICONTROL E-Mail-Verbindungen]** — Select Microsoft Outlook oder Google und folgen Sie dem Anmeldevorgang. Unter [Outlook verbinden](integrations.md#connect-outlook) finden Sie den von Ihnen genehmigten Zugriff und ggf. den Genehmigungspfad des Administrators.
* **[!UICONTROL E-Mail-Signatur]** — Fügen Sie die Signatur hinzu, die in generierten E-Mails verwendet wird, oder aktualisieren Sie sie.

### E-Mail-Zeichnungskontext

![E-Mail-Kontext](assets/profile-email-instructions.png)

Um den Ton, die Struktur und den Stil der E-Mail einheitlich festzulegen, öffnen Sie in den Profileinstellungen die Registerkarte **[!UICONTROL E-Mail-Anweisungen]**. Sie können Profileinstellungen auch erreichen, indem Sie **[!UICONTROL Schreibstil anpassen]** über der Touchpoint-Sequenz eines ausgehenden Workflows auswählen.

Schreiben Sie Ihren Kontext im Bereich **[!UICONTROL E-Mail-Anweisungen]** in reinen Markdown.
Damit können Sie Folgendes definieren:

* Ton und Stimme
* Struktur und Länge
* Personalization und Grußregeln
* Betreffzeilenstil
* Verwendung von Interaktionssignalen
* So werden Metriken, Korrekturpunkte und Kundengeschichten dargestellt

Standardmäßig verwenden Entwürfe einen Kontext im Hausstil, sodass sich Ihre vorhandenen Entwürfe erst ändern, wenn Sie Ihren eigenen Kontext hinzufügen.

## Kalenderkonfiguration

Durch das Verbinden eines Kalenders wird Ihre persönliche Buchungsseite und Ihr Buchungslink in [!DNL Adobe Marketo Qualifier] eingerichtet. Interessenten sehen Ihre offenen Zeiten in ihrer eigenen Zeitzone. Marketo Qualifier fügt den Buchungs-Link zu Ihren Outreach-E-Mails hinzu, sodass Sie keine Zeitplan-URL erstellen oder einfügen müssen.

Verbinden Sie auf der Registerkarte **[!UICONTROL Kalenderkonfiguration]** Ihren Kalender und konfigurieren Sie Besprechungsvoreinstellungen.

* **[!UICONTROL Kalenderverbindung]**—Select **[!UICONTROL Mit Outlook verbinden]** oder **[!UICONTROL Mit Google verbinden]** und dem Anmeldevorgang folgen.
* **[!UICONTROL E-Mail zur Besprechungsbestätigung]**: Definieren Sie Betreff und Text der Bestätigungs-E-Mail, die ein Interessent nach der Buchung eines Meetings erhält. Um einen Team-Link zur Besprechung hinzuzufügen, wählen Sie **[!UICONTROL Microsoft Teams-Besprechungslink einschließen]**.
* **[!UICONTROL Voreinstellungen]** - Legen Sie die standardmäßige Länge der Besprechung und den Puffer zwischen den Besprechungen fest.

Öffnungszeiten entsprechend den Einstellungen für die [Kalenderverfügbarkeit](#calendar-availability). Informationen zur Buchung von Interessenten und dazu, wie Buchungen aufgezeichnet werden, finden Sie unter [Meeting-Buchung](outbound-workflows.md#meeting-booking).

Wenn Sie den Kalender trennen:

* Aktive Buchungslinks funktionieren nicht mehr.
* Auf der Buchungsseite wird eine Meldung über die vorübergehende Nichtverfügbarkeit angezeigt.
* Ihre Einstellungen bleiben beim erneuten Herstellen der Verbindung erhalten.

## Kalenderverfügbarkeit

Die Kalenderverfügbarkeit in Adobe Marketo Qualifier basiert auf zwei Eingaben:

* Ihr vernetzter Outlook- oder Google-Kalender
* Die Verfügbarkeits- und Zeitfensterregeln in **[!UICONTROL Kalenderverfügbarkeit]**

Marketo Qualifier liest den Frei/Belegt-Status, nicht die Ereignisdetails, aus dem verbundenen Kalender. Er kombiniert diesen Status mit Ihren Regeln, um die Zeitfenster zu bestimmen, die potenzielle Kunden buchen können.

Sie können Folgendes konfigurieren:

* Arbeitszeit nach Wochentag
* Mehrere Blöcke pro Tag, z. B. 9:00 Uhr bis 13:00 Uhr bis 17:00 Uhr.
* Ihre Zeitzone
* Meeting-Dauer
* Puffer vor und nach Besprechungen
* Mindestkündigungsfrist
* Buchungsfenster

>[!MORELIKETHIS]
>
>* [Ausgehende Workflows](outbound-workflows.md)
>* [Integrationen](integrations.md)
>* [Aufgaben](tasks.md)
