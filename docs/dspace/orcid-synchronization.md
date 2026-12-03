# **CORCID Integration with LEARN DSpace-CRIS 8 (synchronization)**


**LEARN DSpace-CRIS 8**

[repo.ac.lk](https://repo.ac.lk/?utm_source=chatgpt.com)

## **Part 1 – Create sample research works in ORCID**

### **Step 1.1 – Sign in to ORCID**

1. Open [https://orcid.org/](https://orcid.org/?utm_source=chatgpt.com)
2. Click **Sign in**.
3. Enter your registered email address and password.
4. Open your ORCID profile.

Your ORCID iD will look like:

`0000-0000-0000-0000`

Keep this identifier available because you will use it when importing publications into DSpace.

### **Step 1.2 – Open the Works section**

[Add works manually – ORCID](https://images.openai.com/static-rsc-4/pBG2QzMJKqe56VvB7osHDk51er3tBGAHkYBL9VWZUnubDpxiYDIhwmn9VonW6CItpqI6exPcjRPUFPam6_MTbJziQQq9eWjIxLs-VWzrMxnOX2ouUQ5HJlqyYWdvrNKC0JG8xNv_Iqlvx5nL5Bc_2eUV6g88uQmtu4IpC5TTmyo?purpose=inline)

[support.orcid.org](https://support.orcid.org/hc/en-us/articles/360006896874-Add-works-manually?utm_source=chatgpt.com)

1. Scroll down to the **Works** section.
2. Click **+ Add**.
3. Select **Add work manually**.
4. The manual work-entry form will appear.

ORCID recommends importing genuine research outputs from trusted sources where possible. Manual entry is useful for this controlled demonstration.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://support.orcid.org\&sz=32)

ORCID+1



### **Step 1.3 – Add sample journal article**

Use the following fictional record.

Sample 01

**Digital Transformation in Higher Education: Opportunities and Challenges**

| Field            | Value                                                                    |
| ---------------- | ------------------------------------------------------------------------ |
| Work type        | Journal article                                                          |
| Title            | Digital Transformation in Higher Education: Opportunities and Challenges |
| Journal title    | Sample Journal of Educational Technology                                 |
| Publication date | 2025                                                                     |
| Language         | English                                                                  |
| Country          | Sri Lanka                                                                |
| Visibility       | Everyone                                                                 |

Do not enter an invented DOI or journal ISSN.

Procedure:

1. Select `Journal article`.
2. Enter the title.
3. Enter the journal name.
4. Enter the publication date.
5. Complete the available metadata.
6. Set visibility to **Everyone**.
7. Click **Save changes**.

                                                   |
### **Step 1.4 – Verify ORCID works**

After adding the records:

1. Return to the ORCID profile.
2. Scroll to Works.
3. Confirm that all three records are displayed.
4. Check the visibility of each record.

[Hasta luego, adiós, Auf Wiedersehn, adiós… - ORCID](https://images.openai.com/static-rsc-4/7gyF8SNqJUfH31ZeZX9ut73DTqn1v7kBO-35JR1SfuiywE5eyP_RIYP6tndJQNncgNvRE308jXmmhEU40AP1YJplC-W5Hg5CJSz2wOzlnixXtzX3XnLxDHCb-SxLPqpJcYiIHKhPfzaXppKQObmwjop-hjT0YlCEejk1rVpWBsk?purpose=inline)

[info.orcid.org](https://info.orcid.org/es/hasta-luego-adi%C3%B3s-auf-wiedersehn-adi%C3%B3s/?utm_source=chatgpt.com)

**Why is Everyone visibility important?**

DSpace can retrieve public ORCID works using the ORCID API. Private or restricted works may not appear in the import results when the configured API does not have permission to read them.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://support.orcid.org\&sz=32)

ORCID+1



## **Part 2 – Log in to LEARN DSpace-CRIS 8 using ORCID**

### **Step 2.1 – Open the repository**

Open:

[LEARN Open Digital Repository](https://repo.ac.lk/?utm_source=chatgpt.com)

### **Step 2.2 – Log in with ORCID**

1. Click **Log in**.
2. Select **Log in with ORCID**.
3. Enter your ORCID credentials if requested.
4. Review the authorization request.
5. Authorize the repository.
6. Return to LEARN DSpace.

You should now be able to access MyDSpace.

[HOW TO ENABLE LOGIN BY LDAP ACCOUNT - DSPACE 7](https://images.openai.com/static-rsc-4/QguLNytGJrH33xzplT78B4UHhRLcEVPsyEt1UH5rb2lHa5S311LoJHEd2ealH0gf97-uxWLQtqNILIH86fCDXdNLrjbNmrETIcbu2GftSQ8sl2W_V9-0aSWlUMVNujaOYTQeQi1Bcupm53LrH6qHR3h0sb--efLB24xAkgc0_ZE?purpose=inline)

[groups.google.com](https://groups.google.com/g/dspace-tech/c/4oD9QmR_cn8?utm_source=chatgpt.com)

### **Step 2.3 – Open MyDSpace**

Navigate to MyDSpace.

Your previously shared screenshot shows:

- Drag-and-drop file upload.
- New submission (+) button.
- External-source import button.
- Your submissions.
- Existing Person record: Gayan Jayasinghe.

This is the correct starting point for importing ORCID works.

## **Part 3 – Import ORCID publications into DSpace-CRIS 8**

This is the main practical demonstration.

### **Step 3.1 – Identify the external-source import button**

In your actual MyDSpace screenshot, look at the two buttons to the right of the upload area.

[DSpace](https://images.openai.com/static-rsc-4/cvwX-0gelBSgAOUdaEJwzDR4tc2kcVBaKE2Sv1nwdrH2O86wZm6Y79lX3Q4p-AludFj71koNhSg1H7t2F8Vhse8gCMS4a2LvnbQZBudblqzRhDIN6rKy6feAcRT6r79lzqKGmj_vLY-qMjFLxxnWuXOsAwuwt81YgH-rsjW2jSU?purpose=inline)

[dspace.kaunokolegija.lt](https://dspace.kaunokolegija.lt/instructions?utm_source=chatgpt.com)

| Button                    | Function                     |
| ------------------------- | ---------------------------- |
| Dark button with `+`      | Create a new submission      |
| Document with right arrow | Import from external sources |

Click the **document-with-arrow button**.

### **Step 3.2 – Select the entity type**

The external-source import interface should appear.

1. Find the entity type selection.
2. Select **Publication**.

Why Publication?

In DSpace-CRIS, a publication is a research output entity. ORCID represents the corresponding research output as a Work.

### **Step 3.3 – Select ORCID as the source**

1. Find the external source selection.
2. Select **ORCID**.
3. Enter your ORCID iD in the search field.

Example:

`0000-0000-0000-0000`

4\. Click **Search**.

[Importing ORCID public... | Le Wiki de la Recherche UNIL](https://images.openai.com/static-rsc-4/EnJaPo_mFS6oUkYCZ0PIey1mX4laWLlgKFwR4iMIX8tmW7FgcQr4jWEVquoDfrIcRC28jIyTjJqQVfLvZ_f2KeAvbzSjSXP5XckWNkp7ZfFMeBr6RJDkzhoKFkkhkakA8RTbjyKl5_-l-Zo5i-TwC07LZtjiAJ5qvHY9v2Duq9g?purpose=inline)

[wiki.unil.ch](https://wiki.unil.ch/recherche/books/user-guide/page/importing-orcid-publications-into-iris-from-an-external-source?utm_source=chatgpt.com)

The DSpace 8 ORCID documentation specifically describes this workflow: MyDSpace → Import from external sources → Publication → ORCID → search by ORCID iD.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://wiki.lyrasis.org\&sz=32)

LYRASIS Wiki



### **Step 3.4 – Review the search results**

If the import is successful, DSpace should retrieve your publicly available ORCID works.

Expected sample results:

| ORCID work                                                   | Expected type    |
| ------------------------------------------------------------ | ---------------- |
| Digital Transformation in Higher Education                   | Journal article  |


[ORCID Imports in Faculty Success | Watermark](https://images.openai.com/static-rsc-4/50jZ3AHW3U6RrWec0YPLwUStry_ycwRNCJ8ccwAL_zwltbSXvPtKONJkFD8HaTFkI5xv5HxuqqHarpO_CSIEtGsHxGGPM5ZCBp6BQiW0gGVzSsYX0RxUYKElfJlYuZPwiZtSh65gEbQyEcNACmlfKR0wSIuVtOhw-E4jFdWXasw?purpose=inline)

[digitalmeasures.com](https://www.digitalmeasures.com/activity-insight/docs/orcid.html?utm_source=chatgpt.com)

### **Step 3.5 – Select and import**

1. Review the retrieved publications.
2. Select the required records.
3. Click the available **Import** or **Next** action.
4. Review the publication metadata.
5. Complete any required fields.
6. Save or submit the records according to the displayed workflow.

The available buttons and metadata fields can differ according to the LEARN configuration.

Expected result

Your ORCID publication metadata should now be imported into DSpace as Publication entities.

## **Part 4 – Find imported ORCID publications in DSpace**

After importing the records, there are three places to investigate.

### **Step 4.1 – MyDSpace**

Return to MyDSpace.

Check your submission/entity listing for the newly imported Publication records.

Remember that your existing Person record and imported Publication records are different entity types.

### **Step 4.2 – Research Outputs**

Use the top navigation:

`Research Outputs → Publications`

[Open-source Repository Software: Transforming Digital Resources](https://images.openai.com/static-rsc-4/wQ9T8FeUueLse3Rw5R4Hw2ZyF9T2ciDvnTWoKb2Xz9qiHL3cBORIEyMixX9R8vFOZP4UKYwSl_Uy1KAUHKMcqj7awVUMS1Do3fOR_UA78uu09uc_miXCwq2zzmEJCMzZW0ywtqtUkzgjLiBk8UEHlmS8__ri9qI6DAF7Sc6_34Q?purpose=inline)

[peerbits.com](https://www.peerbits.com/case-studies/open-source-repository-software-development.html?utm_source=chatgpt.com)

1. Open Research Outputs.
2. Select Publications if a submenu is available.
3. Search using the sample publication title.
4. Open the publication record.
5. Review the metadata.


<!--
## **Part 5 – Connect your DSpace researcher profile with ORCID**

This is different from simply logging in with ORCID.

### **Step 5.1 – Open your Person profile**

1. Navigate to **People**.
2. Search for your researcher profile.
3. Open the Person detail page.

Alternatively, use the existing Person record in MyDSpace and click **View**.

### **Step 5.2 – Connect the profile**

Look for an option such as:

- Connect to ORCID
- Connect your ORCID iD
- ORCID connection

If available:

1. Click the connection option.
2. Authorize the DSpace application on ORCID.
3. Return to the Person profile.
4. Verify that the authenticated ORCID iD is displayed.

[DSpace standard Data model and DSpace-CRIS | PPTX](https://images.openai.com/static-rsc-4/Fn9Dl2QJoWkwggjP073naWy88hH1yMoeQo5IrvXpw62sQewFVkxIyHFkgQHDDmjEsbJYBIBL1uP4yVgQl_dqRrIaPpeKpMIUhj7kNLvlepjHNB4gClKJKjxYFKejC03gPM08Uv5r4UUvwTIUpaphR5qbTUw27Za3HVG3CpEjoOI?purpose=inline)

[slideshare.net](https://www.slideshare.net/slideshow/dspace-standard-data-model-and-dspacecris/65936687?utm_source=chatgpt.com)

The DSpace documentation specifies that researcher-profile linking is managed through the Person item detail page.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://wiki.lyrasis.org\&sz=32)

LYRASIS Wiki



### **Step 5.3 – Check the ORCID connection**

Once connected, the Person profile should show the linked ORCID identifier.

An authenticated ORCID connection is normally represented by the green ORCID iD icon on relevant publication landing pages.

A manually entered, unconfirmed ORCID iD can instead be displayed with a grey icon.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://wiki.lyrasis.org\&sz=32)

LYRASIS Wiki



## **Part 6 – Synchronize publications from DSpace to ORCID**

Now test the reverse direction.

## **Bidirectional ORCID integration**

**ORCID**

Works / Publications

Import

**DSpace-CRIS 8**

Publication / Person

Export / Synchronization

**ORCID**

Updated Works

### **Step 6.1 – Open synchronization preferences**

After connecting your Person profile:

1. Open your researcher profile.
2. Look for ORCID synchronization preferences.
3. Review the available synchronization options.
4. Enable publication synchronization if available.

Possible preferences include:

- Biographical information
- Publications
- Projects / Funding

### **Step 6.2 – Review the synchronization queue**

DSpace can maintain a queue of information waiting to be synchronized with ORCID.

If enabled:

1. Open the synchronization queue.
2. Review the publications awaiting synchronization.
3. Select the required publication.
4. Use the manual push option if available.
5. Check the synchronization result.

DSpace also supports automatic synchronization, which can run overnight when configured.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://wiki.lyrasis.org\&sz=32)

LYRASIS Wiki



### **Step 6.3 – Verify the result in ORCID**

1. Open [https://orcid.org/](https://orcid.org/?utm_source=chatgpt.com)
2. Sign in.
3. Navigate to Works.
4. Find the publication sent from DSpace.
5. Check the source of the work.

You should be able to distinguish works added manually by yourself from works added by an institutional service.

### **Important: Requirements for reverse synchronization**

There is a technical difference between importing from ORCID and pushing to ORCID.

DSpace 8 documentation specifies that pushing a Publication to ORCID requires:

- Publication title.
- Valid publication type.
- Publication date.
- At least one supported external identifier.

For example, a genuine DOI, ISBN, or repository Handle can be used when supported by the configured metadata mapping.

**Do not invent identifiers for your fictional sample publications.** They can be useful for testing ORCID-to-DSpace import, but they may fail DSpace-to-ORCID validation. For reverse synchronization, use a genuine publication with a valid identifier.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://wiki.lyrasis.org\&sz=32)

LYRASIS Wiki



## **Part 7 – Technical configuration for LEARN administrators**

If ORCID login and publication import are working but reverse synchronization is unavailable, the DSpace administrator should inspect the server configuration.

| Configuration                             | Purpose                                        |
| ----------------------------------------- | ---------------------------------------------- |
| `local.cfg`                               | ORCID API credentials and integration settings |
| `orcid.synchronization-enabled`           | Enables synchronization                        |
| `orcidqueue`                              | Tracks synchronization events                  |
| `config/modules/orcid.cfg`                | Maps DSpace metadata to ORCID                  |
| `config/spring/api/external-services.xml` | Configures external import providers           |
| `config/spring/api/orcid-services.xml`    | ORCID service and publication mappings         |

The synchronization configuration includes:

```
orcid.synchronization-enabled = true
```

The event dispatcher must also include the ORCID queue consumer:

```
event.dispatcher.default.consumers = versioning, discovery, eperson, orcidqueue
```

These are configuration examples, not instructions to overwrite LEARN's existing settings. The administrator must preserve other configured consumers.


-->

