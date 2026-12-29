Last updated: 2026-12-06

# مكتبة grafeas للغة APL

مكتبة grafeas للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `grafeas`.

## التثبيت

```
عمار مكتبة تحميل grafeas
```

أو من داخل مشروعك:

```apl
استورد grafeas
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `grafeas`، فلازم تكون متسطبة:

```
pip install grafeas
```

## الكلمات اللي بتضيفها

**280 عنصراً عربياً** (الدوال: 224، الثوابت: 56).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `جرافيس_جرافيس_ف_1_أنواع_اتيستاتيون_اتيستاتيون_نوت` | `grafeas.grafeas_v1.types.attestation.AttestationNote` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_اتيستاتيون_اتيستاتيون_وكورينك` | `grafeas.grafeas_v1.types.attestation.AttestationOccurrence` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_اتيستاتيون_جوت` | `grafeas.grafeas_v1.types.attestation.Jwt` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_باكاج_ارتشيتيكتور` | `grafeas.grafeas_v1.types.package.Architecture` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_باكاج_باكاج_نوت` | `grafeas.grafeas_v1.types.package.PackageNote` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_باكاج_باكاج_وكورينك` | `grafeas.grafeas_v1.types.package.PackageOccurrence` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_باكاج_ديستريبوتيون` | `grafeas.grafeas_v1.types.package.Distribution` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_باكاج_فيرسيون` | `grafeas.grafeas_v1.types.package.Version` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_باكاج_لوكاتيون` | `grafeas.grafeas_v1.types.package.Location` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_بروفينانك_ارتيفاكت` | `grafeas.grafeas_v1.types.provenance.Artifact` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_بروفينانك_الياس_كونتيكست` | `grafeas.grafeas_v1.types.provenance.AliasContext` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_بروفينانك_بروجيكت_ريبو_يد` | `grafeas.grafeas_v1.types.provenance.ProjectRepoId` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_بروفينانك_بويلد_بروفينانك` | `grafeas.grafeas_v1.types.provenance.BuildProvenance` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_بروفينانك_جيت_ساورك_كونتيكست` | `grafeas.grafeas_v1.types.provenance.GitSourceContext` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_بروفينانك_جيريت_ساورك_كونتيكست` | `grafeas.grafeas_v1.types.provenance.GerritSourceContext` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_بروفينانك_ريبو_يد` | `grafeas.grafeas_v1.types.provenance.RepoId` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_بروفينانك_ساورك` | `grafeas.grafeas_v1.types.provenance.Source` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_بروفينانك_ساورك_كونتيكست` | `grafeas.grafeas_v1.types.provenance.SourceContext` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_بروفينانك_كلاود_ريبو_ساورك_كونتيكست` | `grafeas.grafeas_v1.types.provenance.CloudRepoSourceContext` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_بروفينانك_كوماند` | `grafeas.grafeas_v1.types.provenance.Command` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_بروفينانك_ملف_هاشيس` | `grafeas.grafeas_v1.types.provenance.FileHashes` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_بروفينانك_هاش` | `grafeas.grafeas_v1.types.provenance.Hash` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_بويلد_بويلد_نوت` | `grafeas.grafeas_v1.types.build.BuildNote` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_بويلد_بويلد_وكورينك` | `grafeas.grafeas_v1.types.build.BuildOccurrence` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_جرافيس_إنشاء_نوت_ريكويست` | `grafeas.grafeas_v1.types.grafeas.CreateNoteRequest` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_جرافيس_إنشاء_وكورينك_ريكويست` | `grafeas.grafeas_v1.types.grafeas.CreateOccurrenceRequest` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_جرافيس_احذف_نوت_ريكويست` | `grafeas.grafeas_v1.types.grafeas.DeleteNoteRequest` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_جرافيس_احذف_وكورينك_ريكويست` | `grafeas.grafeas_v1.types.grafeas.DeleteOccurrenceRequest` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_جرافيس_باتش_إنشاء_نوتيس_ريسبونس` | `grafeas.grafeas_v1.types.grafeas.BatchCreateNotesResponse` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_جرافيس_باتش_إنشاء_نوتيس_ريكويست` | `grafeas.grafeas_v1.types.grafeas.BatchCreateNotesRequest` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_جرافيس_باتش_إنشاء_وكورينسيس_ريسبونس` | `grafeas.grafeas_v1.types.grafeas.BatchCreateOccurrencesResponse` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_جرافيس_باتش_إنشاء_وكورينسيس_ريكويست` | `grafeas.grafeas_v1.types.grafeas.BatchCreateOccurrencesRequest` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_جرافيس_جلب_نوت_ريكويست` | `grafeas.grafeas_v1.types.grafeas.GetNoteRequest` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_جرافيس_جلب_وكورينك_ريكويست` | `grafeas.grafeas_v1.types.grafeas.GetOccurrenceRequest` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_جرافيس_جلب_وكورينك_نوت_ريكويست` | `grafeas.grafeas_v1.types.grafeas.GetOccurrenceNoteRequest` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_جرافيس_حدّث_نوت_ريكويست` | `grafeas.grafeas_v1.types.grafeas.UpdateNoteRequest` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_جرافيس_حدّث_وكورينك_ريكويست` | `grafeas.grafeas_v1.types.grafeas.UpdateOccurrenceRequest` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_جرافيس_قائمة_نوت_وكورينسيس_ريسبونس` | `grafeas.grafeas_v1.types.grafeas.ListNoteOccurrencesResponse` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_جرافيس_قائمة_نوت_وكورينسيس_ريكويست` | `grafeas.grafeas_v1.types.grafeas.ListNoteOccurrencesRequest` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_جرافيس_قائمة_نوتيس_ريسبونس` | `grafeas.grafeas_v1.types.grafeas.ListNotesResponse` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_جرافيس_قائمة_نوتيس_ريكويست` | `grafeas.grafeas_v1.types.grafeas.ListNotesRequest` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_جرافيس_قائمة_وكورينسيس_ريسبونس` | `grafeas.grafeas_v1.types.grafeas.ListOccurrencesResponse` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_جرافيس_قائمة_وكورينسيس_ريكويست` | `grafeas.grafeas_v1.types.grafeas.ListOccurrencesRequest` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_جرافيس_نوت` | `grafeas.grafeas_v1.types.grafeas.Note` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_جرافيس_وكورينك` | `grafeas.grafeas_v1.types.grafeas.Occurrence` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_دس_اتيستاتيون_DSSE_اتيستاتيون_نوت` | `grafeas.grafeas_v1.types.dsse_attestation.DSSEAttestationNote` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_دس_اتيستاتيون_DSSE_اتيستاتيون_وكورينك` | `grafeas.grafeas_v1.types.dsse_attestation.DSSEAttestationOccurrence` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_ديبلويمينت_ديبلويمينت_نوت` | `grafeas.grafeas_v1.types.deployment.DeploymentNote` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_ديبلويمينت_ديبلويمينت_وكورينك` | `grafeas.grafeas_v1.types.deployment.DeploymentOccurrence` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_ديسكوفيري_ديسكوفيري_نوت` | `grafeas.grafeas_v1.types.discovery.DiscoveryNote` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_ديسكوفيري_ديسكوفيري_وكورينك` | `grafeas.grafeas_v1.types.discovery.DiscoveryOccurrence` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_ريسك_CISA_كنون_يكسبلويتيد_فولنيرابيليتيس` | `grafeas.grafeas_v1.types.risk.CISAKnownExploitedVulnerabilities` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_ريسك_ريسك` | `grafeas.grafeas_v1.types.risk.Risk` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_ريسك_يكسبلويت_بريديكتيون_سكورينج_سيستيم` | `grafeas.grafeas_v1.types.risk.ExploitPredictionScoringSystem` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_سبوم_SBOM_ريفيرينك_نوت` | `grafeas.grafeas_v1.types.sbom.SBOMReferenceNote` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_سبوم_SBOM_ريفيرينك_وكورينك` | `grafeas.grafeas_v1.types.sbom.SBOMReferenceOccurrence` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_سبوم_سبوم_ريفيرينك_ينتوتو_بيلود` | `grafeas.grafeas_v1.types.sbom.SbomReferenceIntotoPayload` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_سبوم_سبوم_ريفيرينك_ينتوتو_محمول` | `grafeas.grafeas_v1.types.sbom.SbomReferenceIntotoPredicate` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_سلسا_بروفينانك_زيرو_تو_سلسا_بروفينانك_زيرو_تو` | `grafeas.grafeas_v1.types.slsa_provenance_zero_two.SlsaProvenanceZeroTwo` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_سلسا_بروفينانك_سلسا_بروفينانك` | `grafeas.grafeas_v1.types.slsa_provenance.SlsaProvenance` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_سيفيريتي_سيفيريتي` | `grafeas.grafeas_v1.types.severity.Severity` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_سيكريت_سيكريت_ستاتوس` | `grafeas.grafeas_v1.types.secret.SecretStatus` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_سيكريت_سيكريت_كيند` | `grafeas.grafeas_v1.types.secret.SecretKind` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_سيكريت_سيكريت_لوكاتيون` | `grafeas.grafeas_v1.types.secret.SecretLocation` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_سيكريت_سيكريت_نوت` | `grafeas.grafeas_v1.types.secret.SecretNote` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_سيكريت_سيكريت_وكورينك` | `grafeas.grafeas_v1.types.secret.SecretOccurrence` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_فولنيرابيليتي_فولنيرابيليتي_نوت` | `grafeas.grafeas_v1.types.vulnerability.VulnerabilityNote` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_فولنيرابيليتي_فولنيرابيليتي_وكورينك` | `grafeas.grafeas_v1.types.vulnerability.VulnerabilityOccurrence` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_فيكس_فولنيرابيليتي_اسيسمينت_نوت` | `grafeas.grafeas_v1.types.vex.VulnerabilityAssessmentNote` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_كفس_CVSS` | `grafeas.grafeas_v1.types.cvss.CVSS` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_كفس_CVSS_فيرسيون` | `grafeas.grafeas_v1.types.cvss.CVSSVersion` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_كفس_CVS_سف_3` | `grafeas.grafeas_v1.types.cvss.CVSSv3` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_كومبليانك_كومبليانك_فيرسيون` | `grafeas.grafeas_v1.types.compliance.ComplianceVersion` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_كومبليانك_كومبليانك_نوت` | `grafeas.grafeas_v1.types.compliance.ComplianceNote` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_كومبليانك_كومبليانك_وكورينك` | `grafeas.grafeas_v1.types.compliance.ComplianceOccurrence` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_كومبليانك_نون_كومبليانت_ملف` | `grafeas.grafeas_v1.types.compliance.NonCompliantFile` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_كومون_أساس_يماج` | `grafeas.grafeas_v1.types.common.BaseImage` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_كومون_ديجيست` | `grafeas.grafeas_v1.types.common.Digest` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_كومون_ريلاتيد_ورل` | `grafeas.grafeas_v1.types.common.RelatedUrl` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_كومون_سيجناتور` | `grafeas.grafeas_v1.types.common.Signature` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_كومون_لير_ديتيلس` | `grafeas.grafeas_v1.types.common.LayerDetails` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_كومون_ليسينس` | `grafeas.grafeas_v1.types.common.License` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_كومون_ملف_لوكاتيون` | `grafeas.grafeas_v1.types.common.FileLocation` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_كومون_نوت_كيند` | `grafeas.grafeas_v1.types.common.NoteKind` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_كومون_ينفيلوب` | `grafeas.grafeas_v1.types.common.Envelope` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_كومون_ينفيلوب_سيجناتور` | `grafeas.grafeas_v1.types.common.EnvelopeSignature` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_وبجراد_نوافذ_حدّث` | `grafeas.grafeas_v1.types.upgrade.WindowsUpdate` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_وبجراد_وبجراد_ديستريبوتيون` | `grafeas.grafeas_v1.types.upgrade.UpgradeDistribution` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_وبجراد_وبجراد_نوت` | `grafeas.grafeas_v1.types.upgrade.UpgradeNote` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_وبجراد_وبجراد_وكورينك` | `grafeas.grafeas_v1.types.upgrade.UpgradeOccurrence` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_يماج_فينجيربرينت` | `grafeas.grafeas_v1.types.image.Fingerprint` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_يماج_لير` | `grafeas.grafeas_v1.types.image.Layer` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_يماج_يماج_نوت` | `grafeas.grafeas_v1.types.image.ImageNote` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_يماج_يماج_وكورينك` | `grafeas.grafeas_v1.types.image.ImageOccurrence` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_ينتوتو_بروفينانك_بويلدير_إعداد` | `grafeas.grafeas_v1.types.intoto_provenance.BuilderConfig` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_ينتوتو_بروفينانك_ريسيب` | `grafeas.grafeas_v1.types.intoto_provenance.Recipe` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_ينتوتو_بروفينانك_كومبليتينيس` | `grafeas.grafeas_v1.types.intoto_provenance.Completeness` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_ينتوتو_بروفينانك_ميتاداتا` | `grafeas.grafeas_v1.types.intoto_provenance.Metadata` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_ينتوتو_بروفينانك_ين_توتو_بروفينانك` | `grafeas.grafeas_v1.types.intoto_provenance.InTotoProvenance` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_ينتوتو_ستاتيمينت_سوبجيكت` | `grafeas.grafeas_v1.types.intoto_statement.Subject` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_ينتوتو_ستاتيمينت_ين_توتو_ستاتيمينت` | `grafeas.grafeas_v1.types.intoto_statement.InTotoStatement` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_ينتوتو_ستاتيمينت_ين_توتو_سلسا_بروفينانك_V_1` | `grafeas.grafeas_v1.types.intoto_statement.InTotoSlsaProvenanceV1` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_اسينك_كلينت_جرافيس_اسينك_كلينت` | `grafeas.grafeas_v1.services.grafeas.async_client.GrafeasAsyncClient` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_اسينك_كلينت_جرافيس_اسينك_كلينت_إنشاء_نوت` | `grafeas.grafeas_v1.services.grafeas.async_client.GrafeasAsyncClient.create_note` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_اسينك_كلينت_جرافيس_اسينك_كلينت_إنشاء_وكورينك` | `grafeas.grafeas_v1.services.grafeas.async_client.GrafeasAsyncClient.create_occurrence` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_اسينك_كلينت_جرافيس_اسينك_كلينت_احذف_نوت` | `grafeas.grafeas_v1.services.grafeas.async_client.GrafeasAsyncClient.delete_note` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_اسينك_كلينت_جرافيس_اسينك_كلينت_احذف_وكورينك` | `grafeas.grafeas_v1.services.grafeas.async_client.GrafeasAsyncClient.delete_occurrence` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_اسينك_كلينت_جرافيس_اسينك_كلينت_باتش_إنشاء_نوتيس` | `grafeas.grafeas_v1.services.grafeas.async_client.GrafeasAsyncClient.batch_create_notes` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_اسينك_كلينت_جرافيس_اسينك_كلينت_باتش_إنشاء_وكورينسيس` | `grafeas.grafeas_v1.services.grafeas.async_client.GrafeasAsyncClient.batch_create_occurrences` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_اسينك_كلينت_جرافيس_اسينك_كلينت_بارس_بروجيكت_مسار` | `grafeas.grafeas_v1.services.grafeas.async_client.GrafeasAsyncClient.parse_project_path` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_اسينك_كلينت_جرافيس_اسينك_كلينت_بارس_كومون_بروجيكت_مسار` | `grafeas.grafeas_v1.services.grafeas.async_client.GrafeasAsyncClient.parse_common_project_path` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_اسينك_كلينت_جرافيس_اسينك_كلينت_بارس_كومون_بيلينج_اكاونت_مسار` | `grafeas.grafeas_v1.services.grafeas.async_client.GrafeasAsyncClient.parse_common_billing_account_path` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_اسينك_كلينت_جرافيس_اسينك_كلينت_بارس_كومون_فولدير_مسار` | `grafeas.grafeas_v1.services.grafeas.async_client.GrafeasAsyncClient.parse_common_folder_path` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_اسينك_كلينت_جرافيس_اسينك_كلينت_بارس_كومون_لوكاتيون_مسار` | `grafeas.grafeas_v1.services.grafeas.async_client.GrafeasAsyncClient.parse_common_location_path` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_اسينك_كلينت_جرافيس_اسينك_كلينت_بارس_كومون_ورجانيزاتيون_مسار` | `grafeas.grafeas_v1.services.grafeas.async_client.GrafeasAsyncClient.parse_common_organization_path` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_اسينك_كلينت_جرافيس_اسينك_كلينت_بارس_نوت_مسار` | `grafeas.grafeas_v1.services.grafeas.async_client.GrafeasAsyncClient.parse_note_path` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_اسينك_كلينت_جرافيس_اسينك_كلينت_بارس_وكورينك_مسار` | `grafeas.grafeas_v1.services.grafeas.async_client.GrafeasAsyncClient.parse_occurrence_path` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_اسينك_كلينت_جرافيس_اسينك_كلينت_بروجيكت_مسار` | `grafeas.grafeas_v1.services.grafeas.async_client.GrafeasAsyncClient.project_path` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_اسينك_كلينت_جرافيس_اسينك_كلينت_جلب_نوت` | `grafeas.grafeas_v1.services.grafeas.async_client.GrafeasAsyncClient.get_note` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_اسينك_كلينت_جرافيس_اسينك_كلينت_جلب_وكورينك` | `grafeas.grafeas_v1.services.grafeas.async_client.GrafeasAsyncClient.get_occurrence` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_اسينك_كلينت_جرافيس_اسينك_كلينت_جلب_وكورينك_نوت` | `grafeas.grafeas_v1.services.grafeas.async_client.GrafeasAsyncClient.get_occurrence_note` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_اسينك_كلينت_جرافيس_اسينك_كلينت_حدّث_نوت` | `grafeas.grafeas_v1.services.grafeas.async_client.GrafeasAsyncClient.update_note` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_اسينك_كلينت_جرافيس_اسينك_كلينت_حدّث_وكورينك` | `grafeas.grafeas_v1.services.grafeas.async_client.GrafeasAsyncClient.update_occurrence` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_اسينك_كلينت_جرافيس_اسينك_كلينت_فروم_سيرفيك_اكاونت_معلومات` | `grafeas.grafeas_v1.services.grafeas.async_client.GrafeasAsyncClient.from_service_account_info` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_اسينك_كلينت_جرافيس_اسينك_كلينت_قائمة_نوت_وكورينسيس` | `grafeas.grafeas_v1.services.grafeas.async_client.GrafeasAsyncClient.list_note_occurrences` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_اسينك_كلينت_جرافيس_اسينك_كلينت_قائمة_نوتيس` | `grafeas.grafeas_v1.services.grafeas.async_client.GrafeasAsyncClient.list_notes` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_اسينك_كلينت_جرافيس_اسينك_كلينت_قائمة_وكورينسيس` | `grafeas.grafeas_v1.services.grafeas.async_client.GrafeasAsyncClient.list_occurrences` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_اسينك_كلينت_جرافيس_اسينك_كلينت_كومون_بروجيكت_مسار` | `grafeas.grafeas_v1.services.grafeas.async_client.GrafeasAsyncClient.common_project_path` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_اسينك_كلينت_جرافيس_اسينك_كلينت_كومون_بيلينج_اكاونت_مسار` | `grafeas.grafeas_v1.services.grafeas.async_client.GrafeasAsyncClient.common_billing_account_path` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_اسينك_كلينت_جرافيس_اسينك_كلينت_كومون_فولدير_مسار` | `grafeas.grafeas_v1.services.grafeas.async_client.GrafeasAsyncClient.common_folder_path` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_اسينك_كلينت_جرافيس_اسينك_كلينت_كومون_لوكاتيون_مسار` | `grafeas.grafeas_v1.services.grafeas.async_client.GrafeasAsyncClient.common_location_path` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_اسينك_كلينت_جرافيس_اسينك_كلينت_كومون_ورجانيزاتيون_مسار` | `grafeas.grafeas_v1.services.grafeas.async_client.GrafeasAsyncClient.common_organization_path` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_اسينك_كلينت_جرافيس_اسينك_كلينت_نوت_مسار` | `grafeas.grafeas_v1.services.grafeas.async_client.GrafeasAsyncClient.note_path` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_اسينك_كلينت_جرافيس_اسينك_كلينت_وكورينك_مسار` | `grafeas.grafeas_v1.services.grafeas.async_client.GrafeasAsyncClient.occurrence_path` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_باجيرس_قائمة_نوت_وكورينسيس_اسينك_باجير` | `grafeas.grafeas_v1.services.grafeas.pagers.ListNoteOccurrencesAsyncPager` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_باجيرس_قائمة_نوت_وكورينسيس_باجير` | `grafeas.grafeas_v1.services.grafeas.pagers.ListNoteOccurrencesPager` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_باجيرس_قائمة_نوتيس_اسينك_باجير` | `grafeas.grafeas_v1.services.grafeas.pagers.ListNotesAsyncPager` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_باجيرس_قائمة_نوتيس_باجير` | `grafeas.grafeas_v1.services.grafeas.pagers.ListNotesPager` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_باجيرس_قائمة_وكورينسيس_اسينك_باجير` | `grafeas.grafeas_v1.services.grafeas.pagers.ListOccurrencesAsyncPager` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_باجيرس_قائمة_وكورينسيس_باجير` | `grafeas.grafeas_v1.services.grafeas.pagers.ListOccurrencesPager` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_أساس_جرافيس_ترانسبورت` | `grafeas.grafeas_v1.services.grafeas.transports.base.GrafeasTransport` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_أساس_جرافيس_ترانسبورت_أغلق` | `grafeas.grafeas_v1.services.grafeas.transports.base.GrafeasTransport.close` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_جربك_اسينسيو_جرافيس_جربك_اسينك_IO_ترانسبورت` | `grafeas.grafeas_v1.services.grafeas.transports.grpc_asyncio.GrafeasGrpcAsyncIOTransport` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_جربك_اسينسيو_جرافيس_جربك_اسينك_IO_ترانسبورت_أغلق` | `grafeas.grafeas_v1.services.grafeas.transports.grpc_asyncio.GrafeasGrpcAsyncIOTransport.close` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_جربك_اسينسيو_جرافيس_جربك_اسينك_IO_ترانسبورت_إنشاء_تشانيل` | `grafeas.grafeas_v1.services.grafeas.transports.grpc_asyncio.GrafeasGrpcAsyncIOTransport.create_channel` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_جربك_جرافيس_جربك_ترانسبورت` | `grafeas.grafeas_v1.services.grafeas.transports.grpc.GrafeasGrpcTransport` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_جربك_جرافيس_جربك_ترانسبورت_أغلق` | `grafeas.grafeas_v1.services.grafeas.transports.grpc.GrafeasGrpcTransport.close` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_جربك_جرافيس_جربك_ترانسبورت_إنشاء_تشانيل` | `grafeas.grafeas_v1.services.grafeas.transports.grpc.GrafeasGrpcTransport.create_channel` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ترانسبورت` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestTransport` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ترانسبورت_أغلق` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestTransport.close` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ستوب` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestStub` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بر_إنشاء_نوت` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.pre_create_note` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بر_إنشاء_وكورينك` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.pre_create_occurrence` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بر_احذف_نوت` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.pre_delete_note` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بر_احذف_وكورينك` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.pre_delete_occurrence` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بر_باتش_إنشاء_نوتيس` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.pre_batch_create_notes` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بر_باتش_إنشاء_وكورينسيس` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.pre_batch_create_occurrences` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بر_جلب_نوت` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.pre_get_note` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بر_جلب_وكورينك` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.pre_get_occurrence` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بر_جلب_وكورينك_نوت` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.pre_get_occurrence_note` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بر_حدّث_نوت` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.pre_update_note` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بر_حدّث_وكورينك` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.pre_update_occurrence` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بر_قائمة_نوت_وكورينسيس` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.pre_list_note_occurrences` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بر_قائمة_نوتيس` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.pre_list_notes` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بر_قائمة_وكورينسيس` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.pre_list_occurrences` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بوست_إنشاء_نوت` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.post_create_note` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بوست_إنشاء_نوت_ويث_ميتاداتا` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.post_create_note_with_metadata` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بوست_إنشاء_وكورينك` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.post_create_occurrence` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بوست_إنشاء_وكورينك_ويث_ميتاداتا` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.post_create_occurrence_with_metadata` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بوست_باتش_إنشاء_نوتيس` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.post_batch_create_notes` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بوست_باتش_إنشاء_نوتيس_ويث_ميتاداتا` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.post_batch_create_notes_with_metadata` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بوست_باتش_إنشاء_وكورينسيس` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.post_batch_create_occurrences` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بوست_باتش_إنشاء_وكورينسيس_ويث_ميتاداتا` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.post_batch_create_occurrences_with_metadata` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بوست_جلب_نوت` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.post_get_note` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بوست_جلب_نوت_ويث_ميتاداتا` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.post_get_note_with_metadata` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بوست_جلب_وكورينك` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.post_get_occurrence` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بوست_جلب_وكورينك_نوت` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.post_get_occurrence_note` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بوست_جلب_وكورينك_نوت_ويث_ميتاداتا` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.post_get_occurrence_note_with_metadata` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بوست_جلب_وكورينك_ويث_ميتاداتا` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.post_get_occurrence_with_metadata` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بوست_حدّث_نوت` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.post_update_note` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بوست_حدّث_نوت_ويث_ميتاداتا` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.post_update_note_with_metadata` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بوست_حدّث_وكورينك` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.post_update_occurrence` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بوست_حدّث_وكورينك_ويث_ميتاداتا` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.post_update_occurrence_with_metadata` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بوست_قائمة_نوت_وكورينسيس` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.post_list_note_occurrences` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بوست_قائمة_نوت_وكورينسيس_ويث_ميتاداتا` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.post_list_note_occurrences_with_metadata` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بوست_قائمة_نوتيس` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.post_list_notes` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بوست_قائمة_نوتيس_ويث_ميتاداتا` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.post_list_notes_with_metadata` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بوست_قائمة_وكورينسيس` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.post_list_occurrences` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_جرافيس_ريست_ينتيرسيبتور_بوست_قائمة_وكورينسيس_ويث_ميتاداتا` | `grafeas.grafeas_v1.services.grafeas.transports.rest.GrafeasRestInterceptor.post_list_occurrences_with_metadata` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClient` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت_إنشاء_نوت` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClient.create_note` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت_إنشاء_وكورينك` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClient.create_occurrence` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت_احذف_نوت` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClient.delete_note` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت_احذف_وكورينك` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClient.delete_occurrence` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت_باتش_إنشاء_نوتيس` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClient.batch_create_notes` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت_باتش_إنشاء_وكورينسيس` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClient.batch_create_occurrences` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت_بارس_بروجيكت_مسار` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClient.parse_project_path` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت_بارس_كومون_بروجيكت_مسار` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClient.parse_common_project_path` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت_بارس_كومون_بيلينج_اكاونت_مسار` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClient.parse_common_billing_account_path` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت_بارس_كومون_فولدير_مسار` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClient.parse_common_folder_path` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت_بارس_كومون_لوكاتيون_مسار` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClient.parse_common_location_path` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت_بارس_كومون_ورجانيزاتيون_مسار` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClient.parse_common_organization_path` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت_بارس_نوت_مسار` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClient.parse_note_path` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت_بارس_وكورينك_مسار` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClient.parse_occurrence_path` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت_بروجيكت_مسار` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClient.project_path` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت_جلب_نوت` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClient.get_note` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت_جلب_وكورينك` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClient.get_occurrence` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت_جلب_وكورينك_نوت` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClient.get_occurrence_note` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت_حدّث_نوت` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClient.update_note` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت_حدّث_وكورينك` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClient.update_occurrence` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت_فروم_سيرفيك_اكاونت_معلومات` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClient.from_service_account_info` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت_قائمة_نوت_وكورينسيس` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClient.list_note_occurrences` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت_قائمة_نوتيس` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClient.list_notes` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت_قائمة_وكورينسيس` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClient.list_occurrences` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت_كومون_بروجيكت_مسار` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClient.common_project_path` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت_كومون_بيلينج_اكاونت_مسار` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClient.common_billing_account_path` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت_كومون_فولدير_مسار` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClient.common_folder_path` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت_كومون_لوكاتيون_مسار` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClient.common_location_path` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت_كومون_ورجانيزاتيون_مسار` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClient.common_organization_path` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت_ميتا` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClientMeta` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت_ميتا_جلب_ترانسبورت_كلاس` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClientMeta.get_transport_class` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت_نوت_مسار` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClient.note_path` | دالة |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_جرافيس_كلينت_وكورينك_مسار` | `grafeas.grafeas_v1.services.grafeas.client.GrafeasClient.occurrence_path` | دالة |
| `جرافيس_جرافيس_ف_1_أنواع_باكاج_ارتشيتيكتور_X64` | `grafeas.grafeas_v1.types.package.Architecture.X64` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_باكاج_ارتشيتيكتور_X86` | `grafeas.grafeas_v1.types.package.Architecture.X86` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_باكاج_ارتشيتيكتور_ارتشيتيكتور_ونسبيسيفيد` | `grafeas.grafeas_v1.types.package.Architecture.ARCHITECTURE_UNSPECIFIED` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_سيفيريتي_سيفيريتي_HIGH` | `grafeas.grafeas_v1.types.severity.Severity.HIGH` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_سيفيريتي_سيفيريتي_LOW` | `grafeas.grafeas_v1.types.severity.Severity.LOW` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_سيفيريتي_سيفيريتي_سيفيريتي_ونسبيسيفيد` | `grafeas.grafeas_v1.types.severity.Severity.SEVERITY_UNSPECIFIED` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_سيفيريتي_سيفيريتي_كريتيكال` | `grafeas.grafeas_v1.types.severity.Severity.CRITICAL` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_سيفيريتي_سيفيريتي_ميديوم` | `grafeas.grafeas_v1.types.severity.Severity.MEDIUM` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_سيفيريتي_سيفيريتي_مينيمال` | `grafeas.grafeas_v1.types.severity.Severity.MINIMAL` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_سيكريت_سيكريت_كيند_سيكريت_KIND_AZURE_اكسيس_TOKEN` | `grafeas.grafeas_v1.types.secret.SecretKind.SECRET_KIND_AZURE_ACCESS_TOKEN` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_سيكريت_سيكريت_كيند_سيكريت_KIND_AZURE_يدينتيتي_TOKEN` | `grafeas.grafeas_v1.types.secret.SecretKind.SECRET_KIND_AZURE_IDENTITY_TOKEN` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_سيكريت_سيكريت_كيند_سيكريت_KIND_GCP_API_KEY` | `grafeas.grafeas_v1.types.secret.SecretKind.SECRET_KIND_GCP_API_KEY` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_سيكريت_سيكريت_كيند_سيكريت_KIND_GCP_سيرفيك_اكاونت_KEY` | `grafeas.grafeas_v1.types.secret.SecretKind.SECRET_KIND_GCP_SERVICE_ACCOUNT_KEY` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_سيكريت_سيكريت_كيند_سيكريت_KIND_GCP_وث2_اكسيس_TOKEN` | `grafeas.grafeas_v1.types.secret.SecretKind.SECRET_KIND_GCP_OAUTH2_ACCESS_TOKEN` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_سيكريت_سيكريت_كيند_سيكريت_KIND_GCP_وث2_كلينت_كريدينتيالس` | `grafeas.grafeas_v1.types.secret.SecretKind.SECRET_KIND_GCP_OAUTH2_CLIENT_CREDENTIALS` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_سيكريت_سيكريت_كيند_سيكريت_KIND_انثروبيك_ADMIN_API_KEY` | `grafeas.grafeas_v1.types.secret.SecretKind.SECRET_KIND_ANTHROPIC_ADMIN_API_KEY` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_سيكريت_سيكريت_كيند_سيكريت_KIND_انثروبيك_API_KEY` | `grafeas.grafeas_v1.types.secret.SecretKind.SECRET_KIND_ANTHROPIC_API_KEY` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_سيكريت_سيكريت_كيند_سيكريت_KIND_بيربليكسيتي_API_KEY` | `grafeas.grafeas_v1.types.secret.SecretKind.SECRET_KIND_PERPLEXITY_API_KEY` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_سيكريت_سيكريت_كيند_سيكريت_KIND_جيثوب_APP_USER_TO_سيرفير_TOKEN` | `grafeas.grafeas_v1.types.secret.SecretKind.SECRET_KIND_GITHUB_APP_USER_TO_SERVER_TOKEN` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_سيكريت_سيكريت_كيند_سيكريت_KIND_جيثوب_APP_ريفريش_TOKEN` | `grafeas.grafeas_v1.types.secret.SecretKind.SECRET_KIND_GITHUB_APP_REFRESH_TOKEN` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_سيكريت_سيكريت_كيند_سيكريت_KIND_جيثوب_APP_سيرفير_TO_سيرفير_TOKEN` | `grafeas.grafeas_v1.types.secret.SecretKind.SECRET_KIND_GITHUB_APP_SERVER_TO_SERVER_TOKEN` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_سيكريت_سيكريت_كيند_سيكريت_KIND_جيثوب_FINE_جرينيد_بيرسونال_اكسيس_TOKEN` | `grafeas.grafeas_v1.types.secret.SecretKind.SECRET_KIND_GITHUB_FINE_GRAINED_PERSONAL_ACCESS_TOKEN` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_سيكريت_سيكريت_كيند_سيكريت_KIND_جيثوب_OAUTH_TOKEN` | `grafeas.grafeas_v1.types.secret.SecretKind.SECRET_KIND_GITHUB_OAUTH_TOKEN` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_سيكريت_سيكريت_كيند_سيكريت_KIND_جيثوب_كلاسيك_بيرسونال_اكسيس_TOKEN` | `grafeas.grafeas_v1.types.secret.SecretKind.SECRET_KIND_GITHUB_CLASSIC_PERSONAL_ACCESS_TOKEN` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_سيكريت_سيكريت_كيند_سيكريت_KIND_دوكير_HUB_بيرسونال_اكسيس_TOKEN` | `grafeas.grafeas_v1.types.secret.SecretKind.SECRET_KIND_DOCKER_HUB_PERSONAL_ACCESS_TOKEN` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_سيكريت_سيكريت_كيند_سيكريت_KIND_ستريب_ريستريكتيد_KEY` | `grafeas.grafeas_v1.types.secret.SecretKind.SECRET_KIND_STRIPE_RESTRICTED_KEY` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_سيكريت_سيكريت_كيند_سيكريت_KIND_ستريب_سيكريت_KEY` | `grafeas.grafeas_v1.types.secret.SecretKind.SECRET_KIND_STRIPE_SECRET_KEY` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_سيكريت_سيكريت_كيند_سيكريت_KIND_ستريب_ويبهوك_سيكريت` | `grafeas.grafeas_v1.types.secret.SecretKind.SECRET_KIND_STRIPE_WEBHOOK_SECRET` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_سيكريت_سيكريت_كيند_سيكريت_KIND_هوجينجفاك_API_KEY` | `grafeas.grafeas_v1.types.secret.SecretKind.SECRET_KIND_HUGGINGFACE_API_KEY` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_سيكريت_سيكريت_كيند_سيكريت_KIND_وبيني_API_KEY` | `grafeas.grafeas_v1.types.secret.SecretKind.SECRET_KIND_OPENAI_API_KEY` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_سيكريت_سيكريت_كيند_سيكريت_KIND_ونسبيسيفيد` | `grafeas.grafeas_v1.types.secret.SecretKind.SECRET_KIND_UNSPECIFIED` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_سيكريت_سيكريت_كيند_سيكريت_KIND_ونكنون` | `grafeas.grafeas_v1.types.secret.SecretKind.SECRET_KIND_UNKNOWN` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_كفس_CVSS_فيرسيون_CVSS_فيرسيون_2` | `grafeas.grafeas_v1.types.cvss.CVSSVersion.CVSS_VERSION_2` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_كفس_CVSS_فيرسيون_CVSS_فيرسيون_3` | `grafeas.grafeas_v1.types.cvss.CVSSVersion.CVSS_VERSION_3` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_كفس_CVSS_فيرسيون_CVSS_فيرسيون_4` | `grafeas.grafeas_v1.types.cvss.CVSSVersion.CVSS_VERSION_4` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_كفس_CVSS_فيرسيون_CVSS_فيرسيون_ونسبيسيفيد` | `grafeas.grafeas_v1.types.cvss.CVSSVersion.CVSS_VERSION_UNSPECIFIED` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_كومون_نوت_كيند_BUILD` | `grafeas.grafeas_v1.types.common.NoteKind.BUILD` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_كومون_نوت_كيند_DSSE_اتيستاتيون` | `grafeas.grafeas_v1.types.common.NoteKind.DSSE_ATTESTATION` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_كومون_نوت_كيند_IMAGE` | `grafeas.grafeas_v1.types.common.NoteKind.IMAGE` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_كومون_نوت_كيند_NOTE_KIND_ونسبيسيفيد` | `grafeas.grafeas_v1.types.common.NoteKind.NOTE_KIND_UNSPECIFIED` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_كومون_نوت_كيند_SBOM_ريفيرينك` | `grafeas.grafeas_v1.types.common.NoteKind.SBOM_REFERENCE` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_كومون_نوت_كيند_اتيستاتيون` | `grafeas.grafeas_v1.types.common.NoteKind.ATTESTATION` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_كومون_نوت_كيند_باكاج` | `grafeas.grafeas_v1.types.common.NoteKind.PACKAGE` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_كومون_نوت_كيند_ديبلويمينت` | `grafeas.grafeas_v1.types.common.NoteKind.DEPLOYMENT` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_كومون_نوت_كيند_ديسكوفيري` | `grafeas.grafeas_v1.types.common.NoteKind.DISCOVERY` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_كومون_نوت_كيند_سيكريت` | `grafeas.grafeas_v1.types.common.NoteKind.SECRET` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_كومون_نوت_كيند_فولنيرابيليتي` | `grafeas.grafeas_v1.types.common.NoteKind.VULNERABILITY` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_كومون_نوت_كيند_فولنيرابيليتي_اسيسمينت` | `grafeas.grafeas_v1.types.common.NoteKind.VULNERABILITY_ASSESSMENT` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_كومون_نوت_كيند_كومبليانك` | `grafeas.grafeas_v1.types.common.NoteKind.COMPLIANCE` | ثابت |
| `جرافيس_جرافيس_ف_1_أنواع_كومون_نوت_كيند_وبجراد` | `grafeas.grafeas_v1.types.common.NoteKind.UPGRADE` | ثابت |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_اسينك_كلينت_كلينت_تسجيل_سوبورتيد` | `grafeas.grafeas_v1.services.grafeas.async_client.CLIENT_LOGGING_SUPPORTED` | ثابت |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_أساس_جرافيس_ترانسبورت_افتراضي_HOST` | `grafeas.grafeas_v1.services.grafeas.transports.base.GrafeasTransport.DEFAULT_HOST` | ثابت |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_جربك_اسينسيو_كلينت_تسجيل_سوبورتيد` | `grafeas.grafeas_v1.services.grafeas.transports.grpc_asyncio.CLIENT_LOGGING_SUPPORTED` | ثابت |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_جربك_كلينت_تسجيل_سوبورتيد` | `grafeas.grafeas_v1.services.grafeas.transports.grpc.CLIENT_LOGGING_SUPPORTED` | ثابت |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_ترانسبورتس_ريست_كلينت_تسجيل_سوبورتيد` | `grafeas.grafeas_v1.services.grafeas.transports.rest.CLIENT_LOGGING_SUPPORTED` | ثابت |
| `جرافيس_جرافيس_ف_1_سيرفيسيس_جرافيس_كلينت_كلينت_تسجيل_سوبورتيد` | `grafeas.grafeas_v1.services.grafeas.client.CLIENT_LOGGING_SUPPORTED` | ثابت |
