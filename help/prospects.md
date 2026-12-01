---
title: Interessenten in [!DNL Adobe Marketo Qualifier]
description: Erfahren Sie, wie Sie Ihre Interessentenliste aus CRM-Quellen erstellen, importieren und manuell hinzufügen, Interessentendetails filtern und in [!DNL Adobe Marketo Qualifier] überprüfen.
feature: Agentic AI, Sales Insights, Account Journeys
role: User
TQID: 'https://experienceleague.adobe.com/zf2H5rq1JlIT26LqLPMrm2Mq3tSIrLOiTEw6BXb1w2U'
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: da87d43a-78d4-4b1e-bb4a-743cbd343472
    internal-label: Prospects
subfeature_v2:
  - id: 6aa13f53-6e49-5228-b98a-64c9ebe5af74
    internal-label: Contacts
  - id: 4143255e-1853-5eb6-a189-dece7126669f
    internal-label: Leads
  - id: 78e1f6f5-7122-5e4d-81c3-d3a90e954414
    internal-label: People lists
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 2185b47c53a2382dc2e6baa8bf62bb3118c4410a
workflow-type: tm+mt
source-wordcount: '1339'
ht-degree: 0%
---

# Prospects

Um die Leads und Kontakte anzuzeigen, auf die Sie zugreifen können, wählen Sie **[!UICONTROL Interessenten]** in der linken Navigationsleiste aus. In der Liste können Sie den Status und die letzte Aktivität jedes Interessenten überprüfen.

CRM-Felder, die mit Datensätzen wie „Inhaber“, „Erstellt von“, „Kampagne“ oder „Übergeordnetes Konto“ verknüpft sind, zeigen den Namen des verknüpften Datensatzes an.

![Tabelle mit Interessenten, in der der Lead-Status und die letzte Aktivität für das Interessenten-Management angezeigt werden](./assets/prospects.png){width="800" zoomable="yes"}

* **[!UICONTROL Leads]**, die Ihnen im verbundenen CRM zugewiesen wurden, einschließlich Details aus den verknüpften Kontakten jedes Leads, sofern verfügbar.
* **[!UICONTROL Kontakte]** Kontakte, die Ihnen im verbundenen CRM zugewiesen sind, einschließlich des zugehörigen Kontos. Die Kontaktdaten enthalten auch den Namen des Inhabers. Diese Details sind für Salesforce und Microsoft Dynamics 365 verfügbar.
* **[!UICONTROL Marketing-Highlights]** Interessenten, die über Marketo Engage-Trigger oder Batch-Smart-Kampagnen versendet wurden, einschließlich Interaktionen wie E-Mail-Öffnungen oder -Klicks.
* **[!UICONTROL Personenliste]** Interessenten, die Sie importieren oder manuell hinzufügen.

## Kontaktdetails in der Lead-Liste anzeigen

Die Liste **[!UICONTROL Leads]** kann Details von jedem verknüpften Kontakt jedes Leads neben den Lead-Feldern anzeigen. Zu diesen Details gehören der Name des Kontakts, die E-Mail-Adresse, die Stellenbezeichnung, das Telefon, der Inhaber, das Erstellungs- und Aktualisierungsdatum sowie die Felder, die Ihr Administrator zugeordnet hat.

1. Öffnen Sie in der Liste **[!UICONTROL Leads]** **[!UICONTROL Anzeigeeinstellungen]**.
1. Zeigen Sie die benötigten Kontaktspalten an und ordnen Sie sie neu an.
1. Um Kontaktspalten so zu färben, dass sie leicht von Lead-Spalten zu unterscheiden sind, wählen Sie **[!UICONTROL Spalten aus Kontakten hervorheben]**.

Kontaktspalten, die einen Namen mit einer Lead-Spalte teilen, sind mit ihrer Quelle beschriftet, z. B. **[!UICONTROL Auftragstitel (Kontakt)]**.

Verknüpfte Kontaktdaten sind für Salesforce und Microsoft Dynamics 365 verfügbar. In Salesforce stehen Kontaktdetails für Leads zur Verfügung, die in einen Kontakt konvertiert wurden.

## Interessentenkontext überprüfen und Liste exportieren

Die Liste potenzieller Kundinnen und Kunden fasst zusammen, ob zusätzlicher Kontext für personalisierte Kontaktaufnahme verfügbar ist. In einer Zusammenfassung über der Liste wird die Anzahl der potenziellen Kunden in jedem Status angezeigt, und in der Spalte Kontext wird der Status für jeden potenziellen Kunden angezeigt:

* **[!UICONTROL Angewendet]** Der verfügbare Kontext wurde auf den Interessenten angewendet.
* **[!UICONTROL Teilweise]** Nur ein Teil des verfügbaren Kontexts wurde angewendet.
* **[!UICONTROL Fehlend]** Es ist kein zusätzlicher Kontext verfügbar.

Um die aktuelle Interessentenliste als CSV-Datei herunterzuladen, wählen Sie **[!UICONTROL CSV exportieren]**.

## Interessentenliste erstellen

In der Liste potenzieller Kunden werden Personen aus mehreren Quellen zusammengefasst:

* **CRM-Interessenten**-[!DNL Adobe Marketo Qualifier] importiert automatisch Leads und Kontakte, die dem verbundenen Benutzer zugewiesen sind. Siehe [Integrationen](integrations.md).
* **Importierte Interessenten** - Interessenten aus einer CSV-Datei importiert.
* **Manuell hinzugefügte Interessenten**: In Marketo Qualifier wurden einzelne Interessenten hinzugefügt.

So fügen Sie potenzielle Kunden hinzu, die nicht aus Ihrem CRM stammen:

1. Wählen Sie auf der Seite **[!UICONTROL Interessenten]** **[!UICONTROL Liste der Personen]** aus.

   ![Personenliste](assets/prospects-people-list.png){width="800" zoomable="yes"}

1. Wählen Sie **[!UICONTROL + Personen hinzufügen]** aus und wählen Sie dann **[!UICONTROL CSV importieren]** oder **[!UICONTROL Person hinzufügen]**.

   * Laden Sie für einen CSV-Import eine CSV-Datei im Format `firstname,email` hoch.
     Vorname und E-Mail sind erforderlich. Der Nachname ist optional. Die CSV-Vorlage enthält nicht die CRM-Lead-ID-Spalte, aber Sie können die Spalte und ihre Werte der Datei vor dem Import hinzufügen. Wenn der Import fehlschlägt, überprüfen Sie die Fehlermeldung hinsichtlich der zu korrigierenden Felder oder Werte und laden Sie die Datei erneut hoch.
     Benutzerdefinierte oder zusätzliche CSV-Felder zuordnen, nicht nur die standardmäßigen. Marketo Qualifier speichert diese Werte für jeden Interessenten und stellt sie später zur Verfügung, auch für die [E-Mail-Generierung](outbound-workflows.md#step-5-add-prospects-and-start-email-generation).
   * Um eine Person manuell hinzuzufügen, geben Sie deren Details in das Formular ein.

1. Wählen Sie **[!UICONTROL Speichern]** aus.

## Prospects filtern und suchen

Um die Liste einzugrenzen, wählen Sie **[!UICONTROL Filter]** aus. Sie können nach folgenden Kriterien filtern:

* Status des ausgehenden Workflows
* Erstellt von
* Stellenbezeichnung
* Konto
* Quelle
* Zuletzt aktualisiert

In den **[!UICONTROL Leads]**- und **[!UICONTROL Kontakten]**-Listen akzeptieren Textfilter wie **[!UICONTROL Auftragstitel]** und **[!UICONTROL E-Mail]** bis zu fünf Werte mit dem Contains-Operator. Geben Sie einen Wert ein, drücken Sie die Eingabetaste und fügen Sie dann den nächsten Wert hinzu. Zu den Ergebnissen gehören Interessenten, die einem der Werte entsprechen. Beispiel: Ein Auftragstitelfilter, der `manager` und `director` enthält, gibt Interessenten zurück, deren Titel ein Wort enthält. Diese Filterung ist für Salesforce und Microsoft Dynamics 365 verfügbar. Dieselben Filter können beim [ausgehenden Workflow-Targeting](outbound-workflows.md#step-2-configure-targeting-filters) verwendet werden.

Administratoren können auch zugeordnete CRM-Felder als Filter verfügbar machen. Aktivieren Sie in den **[!UICONTROL Admin-Einstellungen]** **[!UICONTROL Filterable]** für jedes Feld, das Benutzerinnen und Benutzer verwenden, um Interessenten zu finden. Siehe [CRM-Felder zuordnen](integrations.md#map-crm-fields-inbound-mapping).

Unterstützte Felder umfassen Felder, die mit einem anderen CRM-Datensatz verknüpft sind, sowie Zahlenfelder. Verknüpfte Felder nach dem Namen des Datensatzes filtern, z. B. **[!UICONTROL Kampagne]** enthält `Webinar` oder **[!UICONTROL Erstellt von]** ist `Jane`. Verwenden Sie Zahlenfelder, z. B. **[!UICONTROL Nein. von Mitarbeitern]**, um die Interessenten nach Unternehmensgröße oder anderen Zahlen einzugrenzen. Kombinieren Sie diese Bedingungen mit anderen CRM-Filtern oder verwenden Sie sie im [ausgehenden Workflow-Targeting](outbound-workflows.md#step-2-configure-targeting-filters).

In der Liste **[!UICONTROL Leads]** können Sie nach Feldern aus dem verknüpften Kontakt und Konto eines Leads filtern und sie mit Lead-Filtern kombinieren. Ihr Administrator wählt aus, welche Kontakt- und Kontofelder filterbar sind, indem er dieselben Feldzuordnungen verwendet wie die Liste **[!UICONTROL Kontakte]**.

In **[!UICONTROL Meine Opportunity-Kontakte]** können Sie Kontakte auch nach Feldern aus den zugehörigen Opportunitys filtern, z. B. nach Phase, Typ und Abschlussdatum. Opportunity-Felder haben Bezeichnungen wie **[!UICONTROL Phase (Opportunity)]**, die sie von Kontaktfeldern unterscheiden. Ihr Administrator steuert, welche Opportunity-Felder als Filter verfügbar sind.

Sie können Kontakte auch nach Feldern aus ihrem zugehörigen Konto filtern, z. B. Branche, Region oder Kontotyp. Ihr Administrator legt fest, welche Kontofelder gefiltert werden können. Kombinieren Sie Konto-, Kontakt- und Opportunity-Filter, um beispielsweise Kontakte mit einer bestimmten Funktion bei Accounts in einer bestimmten Branche zu finden. Die Filterung der Kontofelder ist für Salesforce und Microsoft Dynamics 365 verfügbar. Dieselben Felder können beim [ausgehenden Workflow-Targeting verwendet werden](outbound-workflows.md#step-2-configure-targeting-filters).

Kontofelder können verknüpfte Datensätze enthalten, z. B. die **[!UICONTROL vom Konto erstellten]**. Das Filtern von Kontakten nach den verknüpften Datensätzen ihres Kontos ist in den Ansichten **[!UICONTROL Alle]**, **[!UICONTROL Meine Kontakte]** und **[!UICONTROL Meine Opportunity-Kontakte]** verfügbar.

### Nach Marketing-Highlights filtern

Überprüfen und priorisieren Sie die von [!DNL Marketo Engage] gesendeten potenziellen Kunden, einschließlich E-Mail-Aktivität, Web-Besuche und Formularausfüllungen. Trigger-Kampagnen senden Interaktionen sofort und Batch-Kampagnen senden bei jeder Ausführung qualifizierte Leads.

So filtern Sie Interessenten nach Marketing-Highlights:

1. **[!UICONTROL Filter]** auswählen.
1. Fügen Sie einen Filter Marketing-Highlights hinzu und legen Sie den Aktivitätstyp, die Kampagne oder andere Attribute fest, um sich auf die wichtige Interaktion zu konzentrieren.

Jeder Interessent zeigt seine neueste [!DNL Marketo]-Aktivität zusammen mit dem aktuellen Verlauf an. Die Aktivität kann zeigen, wie ein Lead eingetroffen ist, z. B. **[!UICONTROL hinzugefügt aus Batch-Kampagne]**.

Marketing-Highlights sind in allen Produktionsregionen verfügbar. Informationen zum Senden von Leads mit dem Flussschritt **[!UICONTROL An Marketo Qualifier senden]** finden Sie unter [Einrichten von Marketing-Highlights](marketing-highlights-setup.md).

## Details des potenziellen Kunden überprüfen

Um das Profil eines Interessenten zu öffnen, wählen Sie den Interessenten aus. Überprüfen Sie die relevanten Informationen, bevor Sie den potenziellen Kunden kontaktieren:

* **Zusammenfassung der KI-Personen**: Eine von der KI geschriebene Momentaufnahme des Leads oder Kontakts und ihrer letzten Interaktion. Verwenden Sie die Zusammenfassung, um die Person schnell zu verstehen, bevor Sie einzelne Aktivitäten überprüfen. Zusammenfassungen der KI-Personen sind auf Instanzen verfügbar, auf denen [!DNL Marketo Optimizer] Prime oder Ultimate ausgeführt wird.
* **Aktivitätsliste** - Eine chronologische Liste, die die letzten 90 Tage der Marketing-Aktivität anzeigt.
* **Zeitleisten-Ansicht** - Eine visuelle Zeitleiste, die die letzten 90 Tage der Marketing-Interaktion kanalübergreifend anzeigt.
* **Angezeigte Inhalte** - Web-Seiten und Assets, die der Interessent angesehen hat. Um ein Element zu öffnen, wählen Sie es aus.

### Vorbereitung für Besprechung generieren

Zusätzlich zur Zusammenfassung der stehenden KI-Personen können Sie auf der Registerkarte **[!UICONTROL Meeting-Recherche]** neben **[!UICONTROL Account-Recherche]** eine Meeting-Vorbereitung generieren, die auf einen bestimmten bevorstehenden Aufruf zugeschnitten ist.

Meetingvorbereitung kombiniert Web-Recherchen zum Interessenten und seinem Unternehmen mit Beweisen aus Fallstudien zu Peer-Kunden, die das von Ihnen verkaufte Produkt verwenden. Fallstudien-Talking können messbare Kundenergebnisse umfassen. Die Quellen werden zu einem kurzen, nach Relevanz sortierten Gesprächsthema zusammengefasst. Jeder Gesprächspunkt identifiziert, ob er aus Fallstudien, Web-Forschung oder beidem stammt. Wenn keine relevanten Fallstudien-Nachweise verfügbar sind, nutzt Meeting Prep Web-Forschung.

* **Zielbasiert**: Wenn der Interessent für einen laufenden ausgehenden Workflow registriert ist, wählen Sie ihn aus. Die Vorbereitung ist auf das Ziel dieses ausgehenden Workflows abgestimmt, z. B. auf die Buchung eines Meetings oder die erneute Interaktion des potenziellen Kunden.
* **Benutzerdefinierte Aufforderung** - Geben Sie das Thema ein, auf das Sie sich vorbereiten möchten, z. B. `Focus on renewal risk` oder `Prepare for a technical deep dive with their IT leader`. Die Vorbereitung entspricht Ihrer Eingabeaufforderung. Die benutzerdefinierte Eingabeaufforderungsoption ist immer dann verfügbar, wenn sich der Interessent nicht in einem laufenden ausgehenden Workflow befindet.

Die Zusammenfassung folgt weiterhin dem von Ihnen ausgewählten Ziel eines ausgehenden Workflows oder einer benutzerdefinierten Eingabeaufforderung. Die Art und Weise, wie Sie die Besprechungsvorbereitung generieren, ändert sich nicht.

>[!MORELIKETHIS]
>
>* [Konten](accounts.md)
>* [Ausgehende Workflows](outbound-workflows.md)
>* [KI-Chat](ai-assistant.md)
