Last updated: 2026-12-06

# مكتبة censys للغة APL

مكتبة censys للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `censys`.

## التثبيت

```
عمار مكتبة تحميل censys
```

أو من داخل مشروعك:

```apl
استورد censys
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `censys`، فلازم تكون متسطبة:

```
pip install censys
```

## الكلمات اللي بتضيفها

**277 عنصراً عربياً** (الدوال: 241، الثوابت: 36).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `سينسيس_اسم_ابي_سينسيس_اسم_API` | `censys.asm.api.CensysAsmAPI` | دالة |
| `سينسيس_اسم_ابي_سينسيس_اسم_API_جلب_وركسباك_يد` | `censys.asm.api.CensysAsmAPI.get_workspace_id` | دالة |
| `سينسيس_اسم_اسيتس_اسيتس_اسيتس` | `censys.asm.assets.assets.Assets` | دالة |
| `سينسيس_اسم_اسيتس_اسيتس_اسيتس_أضف_تاج` | `censys.asm.assets.assets.Assets.add_tag` | دالة |
| `سينسيس_اسم_اسيتس_اسيتس_اسيتس_أضف_كومينت` | `censys.asm.assets.assets.Assets.add_comment` | دالة |
| `سينسيس_اسم_اسيتس_اسيتس_اسيتس_احذف_تاج` | `censys.asm.assets.assets.Assets.delete_tag` | دالة |
| `سينسيس_اسم_اسيتس_اسيتس_اسيتس_احذف_كومينت` | `censys.asm.assets.assets.Assets.delete_comment` | دالة |
| `سينسيس_اسم_اسيتس_اسيتس_اسيتس_جلب_اسيت_حسب_يد` | `censys.asm.assets.assets.Assets.get_asset_by_id` | دالة |
| `سينسيس_اسم_اسيتس_اسيتس_اسيتس_جلب_اسيتس` | `censys.asm.assets.assets.Assets.get_assets` | دالة |
| `سينسيس_اسم_اسيتس_اسيتس_اسيتس_جلب_كومينت_حسب_يد` | `censys.asm.assets.assets.Assets.get_comment_by_id` | دالة |
| `سينسيس_اسم_اسيتس_اسيتس_اسيتس_جلب_كومينتس` | `censys.asm.assets.assets.Assets.get_comments` | دالة |
| `سينسيس_اسم_اسيتس_اسيتس_فورمات_تاج` | `censys.asm.assets.assets.format_tag` | دالة |
| `سينسيس_اسم_اسيتس_دومينس_دومينس_اسيتس` | `censys.asm.assets.domains.DomainsAssets` | دالة |
| `سينسيس_اسم_اسيتس_دومينس_دومينس_اسيتس_جلب_سوبدومينس` | `censys.asm.assets.domains.DomainsAssets.get_subdomains` | دالة |
| `سينسيس_اسم_اسيتس_سوبدومينس_سوبدومينس_اسيتس` | `censys.asm.assets.subdomains.SubdomainsAssets` | دالة |
| `سينسيس_اسم_اسيتس_سوبدومينس_سوبدومينس_اسيتس_جلب_اسيتس` | `censys.asm.assets.subdomains.SubdomainsAssets.get_assets` | دالة |
| `سينسيس_اسم_اسيتس_سيرتيفيكاتيس_سيرتيفيكاتيس_اسيتس` | `censys.asm.assets.certificates.CertificatesAssets` | دالة |
| `سينسيس_اسم_اسيتس_هوستس_هوستس_اسيتس` | `censys.asm.assets.hosts.HostsAssets` | دالة |
| `سينسيس_اسم_اسيتس_وبجيكت_ستوراجيس_وبجيكت_ستوراجيس_اسيتس` | `censys.asm.assets.object_storages.ObjectStoragesAssets` | دالة |
| `سينسيس_اسم_اسيتس_ويب_ينتيتيس_ويب_ينتيتيس_اسيتس` | `censys.asm.assets.web_entities.WebEntitiesAssets` | دالة |
| `سينسيس_اسم_اسيتس_ويب_ينتيتيس_ويب_ينتيتيس_اسيتس_جلب_اسيتس` | `censys.asm.assets.web_entities.WebEntitiesAssets.get_assets` | دالة |
| `سينسيس_اسم_اسيتس_ويب_ينتيتيس_ويب_ينتيتيس_اسيتس_جلب_ينستانسيس` | `censys.asm.assets.web_entities.WebEntitiesAssets.get_instances` | دالة |
| `سينسيس_اسم_بيتا_بيتا` | `censys.asm.beta.Beta` | دالة |
| `سينسيس_اسم_بيتا_بيتا_أضف_كلاود_اسيتس` | `censys.asm.beta.Beta.add_cloud_assets` | دالة |
| `سينسيس_اسم_بيتا_بيتا_جلب_اسيت_كاونتس` | `censys.asm.beta.Beta.get_asset_counts` | دالة |
| `سينسيس_اسم_بيتا_بيتا_جلب_لوجبوك_بيانات` | `censys.asm.beta.Beta.get_logbook_data` | دالة |
| `سينسيس_اسم_بيتا_بيتا_جلب_هوست_كاونتس_حسب_كاونتري` | `censys.asm.beta.Beta.get_host_counts_by_country` | دالة |
| `سينسيس_اسم_بيتا_بيتا_جلب_وسير_وركسباسيس` | `censys.asm.beta.Beta.get_user_workspaces` | دالة |
| `سينسيس_اسم_بيتا_بيتا_جلب_ينبوت_اسيتس` | `censys.asm.beta.Beta.get_input_assets` | دالة |
| `سينسيس_اسم_ريسكس_ريسكس` | `censys.asm.risks.Risks` | دالة |
| `سينسيس_اسم_ريسكس_ريسكس_باتش_ريسك_نوع` | `censys.asm.risks.Risks.patch_risk_type` | دالة |
| `سينسيس_اسم_ريسكس_ريسكس_باتش_ريسك_ينستانسيس` | `censys.asm.risks.Risks.patch_risk_instances` | دالة |
| `سينسيس_اسم_ريسكس_ريسكس_باتش_ريسك_ينستانك` | `censys.asm.risks.Risks.patch_risk_instance` | دالة |
| `سينسيس_اسم_ريسكس_ريسكس_جلب_ريسك_أنواع` | `censys.asm.risks.Risks.get_risk_types` | دالة |
| `سينسيس_اسم_ريسكس_ريسكس_جلب_ريسك_نوع` | `censys.asm.risks.Risks.get_risk_type` | دالة |
| `سينسيس_اسم_ريسكس_ريسكس_جلب_ريسك_يفينتس` | `censys.asm.risks.Risks.get_risk_events` | دالة |
| `سينسيس_اسم_ريسكس_ريسكس_جلب_ريسك_ينستانسيس` | `censys.asm.risks.Risks.get_risk_instances` | دالة |
| `سينسيس_اسم_ريسكس_ريسكس_جلب_ريسك_ينستانك` | `censys.asm.risks.Risks.get_risk_instance` | دالة |
| `سينسيس_اسم_ريسكس_ريسكس_سيرتش_ريسك_ينستانسيس` | `censys.asm.risks.Risks.search_risk_instances` | دالة |
| `سينسيس_اسم_سافيد_كويريس_سافيد_كويريس` | `censys.asm.saved_queries.SavedQueries` | دالة |
| `سينسيس_اسم_سافيد_كويريس_سافيد_كويريس_أضف_سافيد_كويري` | `censys.asm.saved_queries.SavedQueries.add_saved_query` | دالة |
| `سينسيس_اسم_سافيد_كويريس_سافيد_كويريس_احذف_سافيد_كويري_حسب_يد` | `censys.asm.saved_queries.SavedQueries.delete_saved_query_by_id` | دالة |
| `سينسيس_اسم_سافيد_كويريس_سافيد_كويريس_جلب_سافيد_كويري_حسب_يد` | `censys.asm.saved_queries.SavedQueries.get_saved_query_by_id` | دالة |
| `سينسيس_اسم_سافيد_كويريس_سافيد_كويريس_جلب_سافيد_كويريس` | `censys.asm.saved_queries.SavedQueries.get_saved_queries` | دالة |
| `سينسيس_اسم_سافيد_كويريس_سافيد_كويريس_يديت_سافيد_كويري_حسب_يد` | `censys.asm.saved_queries.SavedQueries.edit_saved_query_by_id` | دالة |
| `سينسيس_اسم_سيدس_سيدس` | `censys.asm.seeds.Seeds` | دالة |
| `سينسيس_اسم_سيدس_سيدس_أضف_سيدس` | `censys.asm.seeds.Seeds.add_seeds` | دالة |
| `سينسيس_اسم_سيدس_سيدس_احذف_سيد_حسب_يد` | `censys.asm.seeds.Seeds.delete_seed_by_id` | دالة |
| `سينسيس_اسم_سيدس_سيدس_احذف_سيدس_حسب_لابيل` | `censys.asm.seeds.Seeds.delete_seeds_by_label` | دالة |
| `سينسيس_اسم_سيدس_سيدس_جلب_سيد_حسب_يد` | `censys.asm.seeds.Seeds.get_seed_by_id` | دالة |
| `سينسيس_اسم_سيدس_سيدس_جلب_سيدس` | `censys.asm.seeds.Seeds.get_seeds` | دالة |
| `سينسيس_اسم_سيدس_سيدس_ريبلاك_سيدس_حسب_لابيل` | `censys.asm.seeds.Seeds.replace_seeds_by_label` | دالة |
| `سينسيس_اسم_كلاودس_كلاودس` | `censys.asm.clouds.Clouds` | دالة |
| `سينسيس_اسم_كلاودس_كلاودس_جلب_دومين_كاونتس` | `censys.asm.clouds.Clouds.get_domain_counts` | دالة |
| `سينسيس_اسم_كلاودس_كلاودس_جلب_سوبدومين_كاونتس` | `censys.asm.clouds.Clouds.get_subdomain_counts` | دالة |
| `سينسيس_اسم_كلاودس_كلاودس_جلب_هوست_كاونتس` | `censys.asm.clouds.Clouds.get_host_counts` | دالة |
| `سينسيس_اسم_كلاودس_كلاودس_جلب_وبجيكت_ستور_كاونتس` | `censys.asm.clouds.Clouds.get_object_store_counts` | دالة |
| `سينسيس_اسم_كلاودس_كلاودس_جلب_ونكنون_كاونتس` | `censys.asm.clouds.Clouds.get_unknown_counts` | دالة |
| `سينسيس_اسم_كلينت_اسم_كلينت` | `censys.asm.client.AsmClient` | دالة |
| `سينسيس_اسم_لوجبوك_فورمات_بيانات` | `censys.asm.logbook.format_data` | دالة |
| `سينسيس_اسم_لوجبوك_فيلتيرس` | `censys.asm.logbook.Filters` | دالة |
| `سينسيس_اسم_لوجبوك_لوجبوك` | `censys.asm.logbook.Logbook` | دالة |
| `سينسيس_اسم_لوجبوك_لوجبوك_جلب_كورسور` | `censys.asm.logbook.Logbook.get_cursor` | دالة |
| `سينسيس_اسم_لوجبوك_لوجبوك_جلب_يفينتس` | `censys.asm.logbook.Logbook.get_events` | دالة |
| `سينسيس_اسم_ينفينتوري_ينفينتوري_سيرتش` | `censys.asm.inventory.InventorySearch` | دالة |
| `سينسيس_اسم_ينفينتوري_ينفينتوري_سيرتش_اجريجات` | `censys.asm.inventory.InventorySearch.aggregate` | دالة |
| `سينسيس_اسم_ينفينتوري_ينفينتوري_سيرتش_سيرتش` | `censys.asm.inventory.InventorySearch.search` | دالة |
| `سينسيس_اسم_ينفينتوري_ينفينتوري_سيرتش_فيلدس` | `censys.asm.inventory.InventorySearch.fields` | دالة |
| `سينسيس_سيرتش_ف_1_ابي_سينسيس_سيرتش_AP_يف_1` | `censys.search.v1.api.CensysSearchAPIv1` | دالة |
| `سينسيس_سيرتش_ف_1_ابي_سينسيس_سيرتش_AP_يف_1_اكاونت` | `censys.search.v1.api.CensysSearchAPIv1.account` | دالة |
| `سينسيس_سيرتش_ف_1_ابي_سينسيس_سيرتش_AP_يف_1_كوتا` | `censys.search.v1.api.CensysSearchAPIv1.quota` | دالة |
| `سينسيس_سيرتش_ف_1_بيانات_سينسيس_بيانات` | `censys.search.v1.data.CensysData` | دالة |
| `سينسيس_سيرتش_ف_1_بيانات_سينسيس_بيانات_جلب_سيريس` | `censys.search.v1.data.CensysData.get_series` | دالة |
| `سينسيس_سيرتش_ف_1_بيانات_سينسيس_بيانات_عرض_سيريس` | `censys.search.v1.data.CensysData.view_series` | دالة |
| `سينسيس_سيرتش_ف_1_بيانات_سينسيس_بيانات_عرض_نتيجة` | `censys.search.v1.data.CensysData.view_result` | دالة |
| `سينسيس_سيرتش_ف_2_ابي_سينسيس_سيرتش_AP_يف_2` | `censys.search.v2.api.CensysSearchAPIv2` | دالة |
| `سينسيس_سيرتش_ف_2_ابي_سينسيس_سيرتش_AP_يف_2_أضف_تاج_إلى_دوكومينت` | `censys.search.v2.api.CensysSearchAPIv2.add_tag_to_document` | دالة |
| `سينسيس_سيرتش_ف_2_ابي_سينسيس_سيرتش_AP_يف_2_أضف_كومينت` | `censys.search.v2.api.CensysSearchAPIv2.add_comment` | دالة |
| `سينسيس_سيرتش_ف_2_ابي_سينسيس_سيرتش_AP_يف_2_إنشاء_تاج` | `censys.search.v2.api.CensysSearchAPIv2.create_tag` | دالة |
| `سينسيس_سيرتش_ف_2_ابي_سينسيس_سيرتش_AP_يف_2_اجريجات` | `censys.search.v2.api.CensysSearchAPIv2.aggregate` | دالة |
| `سينسيس_سيرتش_ف_2_ابي_سينسيس_سيرتش_AP_يف_2_احذف_تاج` | `censys.search.v2.api.CensysSearchAPIv2.delete_tag` | دالة |
| `سينسيس_سيرتش_ف_2_ابي_سينسيس_سيرتش_AP_يف_2_احذف_تاج_فروم_دوكومينت` | `censys.search.v2.api.CensysSearchAPIv2.remove_tag_from_document` | دالة |
| `سينسيس_سيرتش_ف_2_ابي_سينسيس_سيرتش_AP_يف_2_احذف_كومينت` | `censys.search.v2.api.CensysSearchAPIv2.delete_comment` | دالة |
| `سينسيس_سيرتش_ف_2_ابي_سينسيس_سيرتش_AP_يف_2_اكاونت` | `censys.search.v2.api.CensysSearchAPIv2.account` | دالة |
| `سينسيس_سيرتش_ف_2_ابي_سينسيس_سيرتش_AP_يف_2_بولك_عرض` | `censys.search.v2.api.CensysSearchAPIv2.bulk_view` | دالة |
| `سينسيس_سيرتش_ف_2_ابي_سينسيس_سيرتش_AP_يف_2_جلب_تاج` | `censys.search.v2.api.CensysSearchAPIv2.get_tag` | دالة |
| `سينسيس_سيرتش_ف_2_ابي_سينسيس_سيرتش_AP_يف_2_جلب_كومينت` | `censys.search.v2.api.CensysSearchAPIv2.get_comment` | دالة |
| `سينسيس_سيرتش_ف_2_ابي_سينسيس_سيرتش_AP_يف_2_جلب_كومينتس` | `censys.search.v2.api.CensysSearchAPIv2.get_comments` | دالة |
| `سينسيس_سيرتش_ف_2_ابي_سينسيس_سيرتش_AP_يف_2_حدّث_تاج` | `censys.search.v2.api.CensysSearchAPIv2.update_tag` | دالة |
| `سينسيس_سيرتش_ف_2_ابي_سينسيس_سيرتش_AP_يف_2_حدّث_كومينت` | `censys.search.v2.api.CensysSearchAPIv2.update_comment` | دالة |
| `سينسيس_سيرتش_ف_2_ابي_سينسيس_سيرتش_AP_يف_2_راو_سيرتش` | `censys.search.v2.api.CensysSearchAPIv2.raw_search` | دالة |
| `سينسيس_سيرتش_ف_2_ابي_سينسيس_سيرتش_AP_يف_2_سيرتش` | `censys.search.v2.api.CensysSearchAPIv2.search` | دالة |
| `سينسيس_سيرتش_ف_2_ابي_سينسيس_سيرتش_AP_يف_2_سيرتش_بوست` | `censys.search.v2.api.CensysSearchAPIv2.search_post` | دالة |
| `سينسيس_سيرتش_ف_2_ابي_سينسيس_سيرتش_AP_يف_2_سيرتش_بوست_راو` | `censys.search.v2.api.CensysSearchAPIv2.search_post_raw` | دالة |
| `سينسيس_سيرتش_ف_2_ابي_سينسيس_سيرتش_AP_يف_2_سيرتش_جلب` | `censys.search.v2.api.CensysSearchAPIv2.search_get` | دالة |
| `سينسيس_سيرتش_ف_2_ابي_سينسيس_سيرتش_AP_يف_2_سيرتش_جلب_راو` | `censys.search.v2.api.CensysSearchAPIv2.search_get_raw` | دالة |
| `سينسيس_سيرتش_ف_2_ابي_سينسيس_سيرتش_AP_يف_2_عرض` | `censys.search.v2.api.CensysSearchAPIv2.view` | دالة |
| `سينسيس_سيرتش_ف_2_ابي_سينسيس_سيرتش_AP_يف_2_قائمة_تاجس_عند_دوكومينت` | `censys.search.v2.api.CensysSearchAPIv2.list_tags_on_document` | دالة |
| `سينسيس_سيرتش_ف_2_ابي_سينسيس_سيرتش_AP_يف_2_قائمة_كل_تاجس` | `censys.search.v2.api.CensysSearchAPIv2.list_all_tags` | دالة |
| `سينسيس_سيرتش_ف_2_ابي_سينسيس_سيرتش_AP_يف_2_كوتا` | `censys.search.v2.api.CensysSearchAPIv2.quota` | دالة |
| `سينسيس_سيرتش_ف_2_سيرتس_سينسيس_سيرتس` | `censys.search.v2.certs.CensysCerts` | دالة |
| `سينسيس_سيرتش_ف_2_سيرتس_سينسيس_سيرتس_اجريجات` | `censys.search.v2.certs.CensysCerts.aggregate` | دالة |
| `سينسيس_سيرتش_ف_2_سيرتس_سينسيس_سيرتس_بولك` | `censys.search.v2.certs.CensysCerts.bulk` | دالة |
| `سينسيس_سيرتش_ف_2_سيرتس_سينسيس_سيرتس_بولك_بوست` | `censys.search.v2.certs.CensysCerts.bulk_post` | دالة |
| `سينسيس_سيرتش_ف_2_سيرتس_سينسيس_سيرتس_بولك_جلب` | `censys.search.v2.certs.CensysCerts.bulk_get` | دالة |
| `سينسيس_سيرتش_ف_2_سيرتس_سينسيس_سيرتس_بولك_عرض` | `censys.search.v2.certs.CensysCerts.bulk_view` | دالة |
| `سينسيس_سيرتش_ف_2_سيرتس_سينسيس_سيرتس_جلب_هوستس_حسب_سيرت` | `censys.search.v2.certs.CensysCerts.get_hosts_by_cert` | دالة |
| `سينسيس_سيرتش_ف_2_سيرتس_سينسيس_سيرتس_جلب_وبسيرفاتيونس` | `censys.search.v2.certs.CensysCerts.get_observations` | دالة |
| `سينسيس_سيرتش_ف_2_سيرتس_سينسيس_سيرتس_راو_سيرتش` | `censys.search.v2.certs.CensysCerts.raw_search` | دالة |
| `سينسيس_سيرتش_ف_2_سيرتس_سينسيس_سيرتس_سيرتش` | `censys.search.v2.certs.CensysCerts.search` | دالة |
| `سينسيس_سيرتش_ف_2_سيرتس_سينسيس_سيرتس_سيرتش_بوست` | `censys.search.v2.certs.CensysCerts.search_post` | دالة |
| `سينسيس_سيرتش_ف_2_سيرتس_سينسيس_سيرتس_سيرتش_بوست_راو` | `censys.search.v2.certs.CensysCerts.search_post_raw` | دالة |
| `سينسيس_سيرتش_ف_2_سيرتس_سينسيس_سيرتس_سيرتش_جلب` | `censys.search.v2.certs.CensysCerts.search_get` | دالة |
| `سينسيس_سيرتش_ف_2_سيرتس_سينسيس_سيرتس_عرض` | `censys.search.v2.certs.CensysCerts.view` | دالة |
| `سينسيس_سيرتش_ف_2_سيرتس_سينسيس_سيرتس_قائمة_سيرتس_ويث_تاج` | `censys.search.v2.certs.CensysCerts.list_certs_with_tag` | دالة |
| `سينسيس_سيرتش_ف_2_هوستس_سينسيس_هوستس` | `censys.search.v2.hosts.CensysHosts` | دالة |
| `سينسيس_سيرتش_ف_2_هوستس_سينسيس_هوستس_اجريجات` | `censys.search.v2.hosts.CensysHosts.aggregate` | دالة |
| `سينسيس_سيرتش_ف_2_هوستس_سينسيس_هوستس_بولك_عرض` | `censys.search.v2.hosts.CensysHosts.bulk_view` | دالة |
| `سينسيس_سيرتش_ف_2_هوستس_سينسيس_هوستس_سيرتش` | `censys.search.v2.hosts.CensysHosts.search` | دالة |
| `سينسيس_سيرتش_ف_2_هوستس_سينسيس_هوستس_عرض` | `censys.search.v2.hosts.CensysHosts.view` | دالة |
| `سينسيس_سيرتش_ف_2_هوستس_سينسيس_هوستس_عرض_هوست_ديف` | `censys.search.v2.hosts.CensysHosts.view_host_diff` | دالة |
| `سينسيس_سيرتش_ف_2_هوستس_سينسيس_هوستس_عرض_هوست_سيرتيفيكاتيس` | `censys.search.v2.hosts.CensysHosts.view_host_certificates` | دالة |
| `سينسيس_سيرتش_ف_2_هوستس_سينسيس_هوستس_عرض_هوست_ناميس` | `censys.search.v2.hosts.CensysHosts.view_host_names` | دالة |
| `سينسيس_سيرتش_ف_2_هوستس_سينسيس_هوستس_عرض_هوست_يفينتس` | `censys.search.v2.hosts.CensysHosts.view_host_events` | دالة |
| `سينسيس_سيرتش_ف_2_هوستس_سينسيس_هوستس_قائمة_هوستس_ويث_تاج` | `censys.search.v2.hosts.CensysHosts.list_hosts_with_tag` | دالة |
| `سينسيس_سيرتش_ف_2_هوستس_سينسيس_هوستس_ميتاداتا` | `censys.search.v2.hosts.CensysHosts.metadata` | دالة |
| `سينسيس_سيرتش_كلينت_سيرتش_كلينت` | `censys.search.client.SearchClient` | دالة |
| `سينسيس_كلي_ارجس_جلب_بارسير` | `censys.cli.args.get_parser` | دالة |
| `سينسيس_كلي_كوماندس_إعداد_تضمين` | `censys.cli.commands.config.include` | دالة |
| `سينسيس_كلي_كوماندس_إعداد_كلي_إعداد` | `censys.cli.commands.config.cli_config` | دالة |
| `سينسيس_كلي_كوماندس_اسم_أضف_سيد_ارجومينتس` | `censys.cli.commands.asm.add_seed_arguments` | دالة |
| `سينسيس_كلي_كوماندس_اسم_تضمين` | `censys.cli.commands.asm.include` | دالة |
| `سينسيس_كلي_كوماندس_اسم_جلب_سيدس_فروم_بارامس` | `censys.cli.commands.asm.get_seeds_from_params` | دالة |
| `سينسيس_كلي_كوماندس_اسم_جلب_سيدس_فروم_كسمل` | `censys.cli.commands.asm.get_seeds_from_xml` | دالة |
| `سينسيس_كلي_كوماندس_اسم_كلي_أضف_سافيد_كويري` | `censys.cli.commands.asm.cli_add_saved_query` | دالة |
| `سينسيس_كلي_كوماندس_اسم_كلي_أضف_سيدس` | `censys.cli.commands.asm.cli_add_seeds` | دالة |
| `سينسيس_كلي_كوماندس_اسم_كلي_احذف_سافيد_كويري_حسب_يد` | `censys.cli.commands.asm.cli_delete_saved_query_by_id` | دالة |
| `سينسيس_كلي_كوماندس_اسم_كلي_احذف_سيدس` | `censys.cli.commands.asm.cli_delete_seeds` | دالة |
| `سينسيس_كلي_كوماندس_اسم_كلي_احذف_سيدس_ويث_لابيل` | `censys.cli.commands.asm.cli_delete_seeds_with_label` | دالة |
| `سينسيس_كلي_كوماندس_اسم_كلي_احذف_كل_سيدس` | `censys.cli.commands.asm.cli_delete_all_seeds` | دالة |
| `سينسيس_كلي_كوماندس_اسم_كلي_اسم_إعداد` | `censys.cli.commands.asm.cli_asm_config` | دالة |
| `سينسيس_كلي_كوماندس_اسم_كلي_جلب_سافيد_كويري_حسب_يد` | `censys.cli.commands.asm.cli_get_saved_query_by_id` | دالة |
| `سينسيس_كلي_كوماندس_اسم_كلي_ريبلاك_سيدس_ويث_لابيل` | `censys.cli.commands.asm.cli_replace_seeds_with_label` | دالة |
| `سينسيس_كلي_كوماندس_اسم_كلي_سيرتش` | `censys.cli.commands.asm.cli_search` | دالة |
| `سينسيس_كلي_كوماندس_اسم_كلي_قائمة_سافيد_كويريس` | `censys.cli.commands.asm.cli_list_saved_queries` | دالة |
| `سينسيس_كلي_كوماندس_اسم_كلي_قائمة_سيدس` | `censys.cli.commands.asm.cli_list_seeds` | دالة |
| `سينسيس_كلي_كوماندس_اسم_كلي_يديت_سافيد_كويري_حسب_يد` | `censys.cli.commands.asm.cli_edit_saved_query_by_id` | دالة |
| `سينسيس_كلي_كوماندس_اسم_كلي_يكسيكوت_سافيد_كويري_حسب_اسم` | `censys.cli.commands.asm.cli_execute_saved_query_by_name` | دالة |
| `سينسيس_كلي_كوماندس_اسم_كلي_يكسيكوت_سافيد_كويري_حسب_يد` | `censys.cli.commands.asm.cli_execute_saved_query_by_id` | دالة |
| `سينسيس_كلي_كوماندس_اسم_كونسول_امسح_سطر` | `censys.cli.commands.asm.console_clear_line` | دالة |
| `سينسيس_كلي_كوماندس_اكاونت_تضمين` | `censys.cli.commands.account.include` | دالة |
| `سينسيس_كلي_كوماندس_اكاونت_كلي_اكاونت` | `censys.cli.commands.account.cli_account` | دالة |
| `سينسيس_كلي_كوماندس_سوبدومينس_برينت_سوبدومينس` | `censys.cli.commands.subdomains.print_subdomains` | دالة |
| `سينسيس_كلي_كوماندس_سوبدومينس_تضمين` | `censys.cli.commands.subdomains.include` | دالة |
| `سينسيس_كلي_كوماندس_سوبدومينس_كلي_سوبدومينس` | `censys.cli.commands.subdomains.cli_subdomains` | دالة |
| `سينسيس_كلي_كوماندس_سيرتش_تضمين` | `censys.cli.commands.search.include` | دالة |
| `سينسيس_كلي_كوماندس_سيرتش_فيلدس_كومبليتير` | `censys.cli.commands.search.fields_completer` | دالة |
| `سينسيس_كلي_كوماندس_سيرتش_كلي_سيرتش` | `censys.cli.commands.search.cli_search` | دالة |
| `سينسيس_كلي_كوماندس_عرض_تضمين` | `censys.cli.commands.view.include` | دالة |
| `سينسيس_كلي_كوماندس_عرض_كلي_عرض` | `censys.cli.commands.view.cli_view` | دالة |
| `سينسيس_كلي_كوماندس_هنري_تضمين` | `censys.cli.commands.hnri.include` | دالة |
| `سينسيس_كلي_كوماندس_هنري_سينسيس_HNRI` | `censys.cli.commands.hnri.CensysHNRI` | دالة |
| `سينسيس_كلي_كوماندس_هنري_سينسيس_HNRI_ترانسلات_ريسك` | `censys.cli.commands.hnri.CensysHNRI.translate_risk` | دالة |
| `سينسيس_كلي_كوماندس_هنري_سينسيس_HNRI_جلب_كورينت_يب` | `censys.cli.commands.hnri.CensysHNRI.get_current_ip` | دالة |
| `سينسيس_كلي_كوماندس_هنري_سينسيس_HNRI_ريسكس_إلى_نص` | `censys.cli.commands.hnri.CensysHNRI.risks_to_string` | دالة |
| `سينسيس_كلي_كوماندس_هنري_سينسيس_HNRI_عرض_كورينت_يب_ريسكس` | `censys.cli.commands.hnri.CensysHNRI.view_current_ip_risks` | دالة |
| `سينسيس_كلي_كوماندس_هنري_سينسيس_HNRI_ماك_ريسكس_ينتو_تابل` | `censys.cli.commands.hnri.CensysHNRI.make_risks_into_table` | دالة |
| `سينسيس_كلي_كوماندس_هنري_كلي_هنري` | `censys.cli.commands.hnri.cli_hnri` | دالة |
| `سينسيس_كلي_مين` | `censys.cli.main` | دالة |
| `سينسيس_كلي_وتيلس_اكتب_ملف` | `censys.cli.utils.write_file` | دالة |
| `سينسيس_كلي_وتيلس_برينت_وروت_ملف` | `censys.cli.utils.print_wrote_file` | دالة |
| `سينسيس_كلي_وتيلس_فاليد_تاريخ_ووقت_نوع` | `censys.cli.utils.valid_datetime_type` | دالة |
| `سينسيس_كومون_أساس_سينسيس_API_أساس` | `censys.common.base.CensysAPIBase` | دالة |
| `سينسيس_كومون_إعداد_اكتب_إعداد` | `censys.common.config.write_config` | دالة |
| `سينسيس_كومون_إعداد_جلب_إعداد` | `censys.common.config.get_config` | دالة |
| `سينسيس_كومون_إعداد_جلب_إعداد_مسار` | `censys.common.config.get_config_path` | دالة |
| `سينسيس_كومون_ديبريكاتيون_ديبريكاتيون_مزخرف` | `censys.common.deprecation.DeprecationDecorator` | دالة |
| `سينسيس_كومون_وتيلس_فورمات_رفك_3339` | `censys.common.utils.format_rfc3339` | دالة |
| `سينسيس_كومون_وتيلس_فورمات_يسو_8601` | `censys.common.utils.format_iso8601` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_API_استثناء` | `censys.common.exceptions.CensysAPIException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_CLI_استثناء` | `censys.common.exceptions.CensysCLIException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_JSON_ديكود_استثناء` | `censys.common.exceptions.CensysJSONDecodeException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_اب_دون_فور_مينتينانك_استثناء` | `censys.common.exceptions.CensysAppDownForMaintenanceException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_استثناء` | `censys.common.exceptions.CensysException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_استثناء_مابير` | `censys.common.exceptions.CensysExceptionMapper` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_اسم_استثناء` | `censys.common.exceptions.CensysAsmException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_اسم_وناوثوريزيد_استثناء` | `censys.common.exceptions.CensysAsmUnauthorizedException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_اسوسياتيد_اسيتس_ثريشولد_وارنينج_استثناء` | `censys.common.exceptions.CensysAssociatedAssetsThresholdWarningException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_اسيت_نوت_فاوند_استثناء` | `censys.common.exceptions.CensysAssetNotFoundException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_اسيت_يكسكلوديد_استثناء` | `censys.common.exceptions.CensysAssetExcludedException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_باج_رقم_اوت_من_مدى_استثناء` | `censys.common.exceptions.CensysPageNumberOutOfRangeException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_باد_JSON_بودي_استثناء` | `censys.common.exceptions.CensysBadJSONBodyException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_تاج_كولور_تو_لونج_استثناء` | `censys.common.exceptions.CensysTagColorTooLongException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_تاج_كولور_يملك_تريلينج_ور_ليدينج_وهيتيسباك_استثناء` | `censys.common.exceptions.CensysTagColorHasTrailingOrLeadingWhitespaceException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_تاج_لابيل_تو_لونج_استثناء` | `censys.common.exceptions.CensysTagLabelTooLongException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_تاج_لابيلس_ديفير_فقط_ين_كاسينج_استثناء` | `censys.common.exceptions.CensysTagLabelsDifferOnlyInCasingException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_تاج_هل_يمبتي_نص_استثناء` | `censys.common.exceptions.CensysTagIsEmptyStringException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_تاج_يملك_تريلينج_ور_ليدينج_وهيتيسباك_استثناء` | `censys.common.exceptions.CensysTagHasTrailingOrLeadingWhitespaceException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_تو_سون_إلى_ريسيند_ينفيت_استثناء` | `censys.common.exceptions.CensysTooSoonToResendInviteException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_تو_كثير_ريكويستس_استثناء` | `censys.common.exceptions.CensysTooManyRequestsException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_تو_كثير_ينبوت_نوديس_استثناء` | `censys.common.exceptions.CensysTooManyInputNodesException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_تيم_نوت_فاوند_استثناء` | `censys.common.exceptions.CensysTeamNotFoundException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_دومين_نوت_فاوند_استثناء` | `censys.common.exceptions.CensysDomainNotFoundException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_ريسك_نوت_فاوند_استثناء` | `censys.common.exceptions.CensysRiskNotFoundException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_سوبدومين_نوت_فاوند_استثناء` | `censys.common.exceptions.CensysSubdomainNotFoundException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_سيد_نوت_فاوند_استثناء` | `censys.common.exceptions.CensysSeedNotFoundException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_سيرتش_API_خطأ_استثناء` | `censys.common.exceptions.CensysSearchAPIErrorException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_سيرتش_API_مهلة_استثناء` | `censys.common.exceptions.CensysSearchAPITimeoutException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_سيرتش_استثناء` | `censys.common.exceptions.CensysSearchException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_سيرتيفيكات_نوت_فاوند_استثناء` | `censys.common.exceptions.CensysCertificateNotFoundException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_كانوت_إنشاء_تاج_ويث_جديد_كولور_استثناء` | `censys.common.exceptions.CensysCannotCreateTagWithNewColorException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_كانوت_احذف_نون_سيدس_استثناء` | `censys.common.exceptions.CensysCannotRemoveNonSeedsException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_كانوت_احذف_نون_يكسيستينت_سيدس_استثناء` | `censys.common.exceptions.CensysCannotRemoveNonExistentSeedsException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_كومينت_نوت_فاوند_استثناء` | `censys.common.exceptions.CensysCommentNotFoundException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_معدل_حد_يكسيديد_استثناء` | `censys.common.exceptions.CensysRateLimitExceededException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_ميسينج_ابي_مفتاح_استثناء` | `censys.common.exceptions.CensysMissingApiKeyException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_نوت_A_سيد_استثناء` | `censys.common.exceptions.CensysNotASeedException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_نوت_فاوند_استثناء` | `censys.common.exceptions.CensysNotFoundException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_نيد_كونفيرماتيون_إلى_احذف_بارينت_سيدس_استثناء` | `censys.common.exceptions.CensysNeedConfirmationToRemoveParentSeedsException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_هوست_نوت_فاوند_استثناء` | `censys.common.exceptions.CensysHostNotFoundException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_وناوثوريزيد_استثناء` | `censys.common.exceptions.CensysUnauthorizedException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_ينتيرنال_سيرفير_استثناء` | `censys.common.exceptions.CensysInternalServerException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_ينتيرنال_سيرفير_خطأ_استثناء` | `censys.common.exceptions.CensysInternalServerErrorException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_ينفاليد_API_مفتاح_استثناء` | `censys.common.exceptions.CensysInvalidAPIKeyException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_ينفاليد_I_بف_4_ادريس_استثناء` | `censys.common.exceptions.CensysInvalidIPv4AddressException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_ينفاليد_اوث_توكين_استثناء` | `censys.common.exceptions.CensysInvalidAuthTokenException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_ينفاليد_باج_حجم_استثناء` | `censys.common.exceptions.CensysInvalidPageSizeException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_ينفاليد_تاريخ_استثناء` | `censys.common.exceptions.CensysInvalidDateException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_ينفاليد_ريكويست_استثناء` | `censys.common.exceptions.CensysInvalidRequestException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_ينفاليد_سيد_بيانات_استثناء` | `censys.common.exceptions.CensysInvalidSeedDataException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_ينفاليد_سيد_نوع_استثناء` | `censys.common.exceptions.CensysInvalidSeedTypeException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_ينفاليد_سيرتش_API_ريسبونس_استثناء` | `censys.common.exceptions.CensysInvalidSearchAPIResponseException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_ينفاليد_كلاود_استثناء` | `censys.common.exceptions.CensysInvalidCloudException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_ينفاليد_كلاود_اسيت_بيانات_استثناء` | `censys.common.exceptions.CensysInvalidCloudAssetDataException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_ينفاليد_كولور_استثناء` | `censys.common.exceptions.CensysInvalidColorException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_ينفاليد_كومينت_HTML_استثناء` | `censys.common.exceptions.CensysInvalidCommentHTMLException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_ينفاليد_كومينت_استثناء` | `censys.common.exceptions.CensysInvalidCommentException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_ينفاليد_كيوردس_ين_بودي_استثناء` | `censys.common.exceptions.CensysInvalidKeywordsInBodyException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_ينفاليد_لوجبوك_كورسور_استثناء` | `censys.common.exceptions.CensysInvalidLogbookCursorException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_ينفاليد_وبجيكت_ستوراج_اسيت_نوت_فاوند_استثناء` | `censys.common.exceptions.CensysInvalidObjectStorageAssetNotFoundException` | دالة |
| `سينسيس_كومون_يكسيبتيونس_سينسيس_ينفاليد_وبجيكت_ستوراج_اسيت_يدينتيفير_استثناء` | `censys.common.exceptions.CensysInvalidObjectStorageAssetIdentifierException` | دالة |
| `سينسيس_اسم_ابي_افتراضي` | `censys.asm.api.DEFAULT` | ثابت |
| `سينسيس_اسم_ابي_سينسيس_اسم_API_افتراضي_URL` | `censys.asm.api.CensysAsmAPI.DEFAULT_URL` | ثابت |
| `سينسيس_اسم_لوجبوك_فيلتيرس_CERT` | `censys.asm.logbook.Filters.CERT` | ثابت |
| `سينسيس_اسم_لوجبوك_فيلتيرس_CERT_RISK` | `censys.asm.logbook.Filters.CERT_RISK` | ثابت |
| `سينسيس_اسم_لوجبوك_فيلتيرس_HOST` | `censys.asm.logbook.Filters.HOST` | ثابت |
| `سينسيس_اسم_لوجبوك_فيلتيرس_HOST_CERT` | `censys.asm.logbook.Filters.HOST_CERT` | ثابت |
| `سينسيس_اسم_لوجبوك_فيلتيرس_HOST_PORT` | `censys.asm.logbook.Filters.HOST_PORT` | ثابت |
| `سينسيس_اسم_لوجبوك_فيلتيرس_HOST_RISK` | `censys.asm.logbook.Filters.HOST_RISK` | ثابت |
| `سينسيس_اسم_لوجبوك_فيلتيرس_HOST_بروتوكول` | `censys.asm.logbook.Filters.HOST_PROTOCOL` | ثابت |
| `سينسيس_اسم_لوجبوك_فيلتيرس_HOST_سوفتوار` | `censys.asm.logbook.Filters.HOST_SOFTWARE` | ثابت |
| `سينسيس_اسم_لوجبوك_فيلتيرس_HOST_فولنيرابيليتي` | `censys.asm.logbook.Filters.HOST_VULNERABILITY` | ثابت |
| `سينسيس_اسم_لوجبوك_فيلتيرس_دومين` | `censys.asm.logbook.Filters.DOMAIN` | ثابت |
| `سينسيس_اسم_لوجبوك_فيلتيرس_دومين_MAIL_يكستشانج_سيرفير` | `censys.asm.logbook.Filters.DOMAIN_MAIL_EXCHANGE_SERVER` | ثابت |
| `سينسيس_اسم_لوجبوك_فيلتيرس_دومين_NAME_سيرفير` | `censys.asm.logbook.Filters.DOMAIN_NAME_SERVER` | ثابت |
| `سينسيس_اسم_لوجبوك_فيلتيرس_دومين_RISK` | `censys.asm.logbook.Filters.DOMAIN_RISK` | ثابت |
| `سينسيس_اسم_لوجبوك_فيلتيرس_دومين_ريجيسترار` | `censys.asm.logbook.Filters.DOMAIN_REGISTRAR` | ثابت |
| `سينسيس_اسم_لوجبوك_فيلتيرس_دومين_سوبدومين` | `censys.asm.logbook.Filters.DOMAIN_SUBDOMAIN` | ثابت |
| `سينسيس_اسم_لوجبوك_فيلتيرس_دومين_يكسبيراتيون_DATE` | `censys.asm.logbook.Filters.DOMAIN_EXPIRATION_DATE` | ثابت |
| `سينسيس_سيرتش_ف_1_ابي_افتراضي` | `censys.search.v1.api.DEFAULT` | ثابت |
| `سينسيس_سيرتش_ف_1_ابي_سينسيس_سيرتش_AP_يف_1_افتراضي_URL` | `censys.search.v1.api.CensysSearchAPIv1.DEFAULT_URL` | ثابت |
| `سينسيس_سيرتش_ف_2_ابي_افتراضي` | `censys.search.v2.api.DEFAULT` | ثابت |
| `سينسيس_سيرتش_ف_2_ابي_سينسيس_سيرتش_AP_يف_2_INDEX_NAME` | `censys.search.v2.api.CensysSearchAPIv2.INDEX_NAME` | ثابت |
| `سينسيس_سيرتش_ف_2_ابي_سينسيس_سيرتش_AP_يف_2_افتراضي_URL` | `censys.search.v2.api.CensysSearchAPIv2.DEFAULT_URL` | ثابت |
| `سينسيس_سيرتش_ف_2_سيرتس_سينسيس_سيرتس_INDEX_NAME` | `censys.search.v2.certs.CensysCerts.INDEX_NAME` | ثابت |
| `سينسيس_سيرتش_ف_2_هوستس_سينسيس_هوستس_INDEX_NAME` | `censys.search.v2.hosts.CensysHosts.INDEX_NAME` | ثابت |
| `سينسيس_كلي_ارجس_افتراضي` | `censys.cli.args.DEFAULT` | ثابت |
| `سينسيس_كلي_كوماندس_إعداد_افتراضي` | `censys.cli.commands.config.DEFAULT` | ثابت |
| `سينسيس_كلي_كوماندس_اسم_افتراضي` | `censys.cli.commands.asm.DEFAULT` | ثابت |
| `سينسيس_كلي_وتيلس_افتراضي` | `censys.cli.utils.DEFAULT` | ثابت |
| `سينسيس_كومون_أساس_سينسيس_API_أساس_افتراضي_MAX_ريتريس` | `censys.common.base.CensysAPIBase.DEFAULT_MAX_RETRIES` | ثابت |
| `سينسيس_كومون_أساس_سينسيس_API_أساس_افتراضي_USER_AGENT` | `censys.common.base.CensysAPIBase.DEFAULT_USER_AGENT` | ثابت |
| `سينسيس_كومون_أساس_سينسيس_API_أساس_افتراضي_مهلة` | `censys.common.base.CensysAPIBase.DEFAULT_TIMEOUT` | ثابت |
| `سينسيس_كومون_إعداد_HOME_PATH` | `censys.common.config.HOME_PATH` | ثابت |
| `سينسيس_كومون_إعداد_إعداد_PATH` | `censys.common.config.CONFIG_PATH` | ثابت |
| `سينسيس_كومون_إعداد_افتراضي` | `censys.common.config.DEFAULT` | ثابت |
| `سينسيس_كومون_إعداد_سينسيس_PATH` | `censys.common.config.CENSYS_PATH` | ثابت |
