# مكتبة nbconvert للغة APL

تحويل الدفاتر. كلمات عربية للغة APL تلف حزمة Python الحقيقية `nbconvert`.

## التثبيت

```
عمار مكتبة تحميل nbconvert
```

أو من داخل مشروعك:

```apl
استورد nbconvert
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `nbconvert`، فلازم تكون متسطبة:

```
pip install nbconvert
```

## الكلمات اللي بتضيفها

**240 عنصراً عربياً** (الدوال: 221، الثوابت: 19).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `إن_بي_كونفرت_بريبروسيسورس_أساس_بريبروسيسور` | `nbconvert.preprocessors.base.Preprocessor` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_أساس_بريبروسيسور_بريبروسيس` | `nbconvert.preprocessors.base.Preprocessor.preprocess` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_أساس_بريبروسيسور_بريبروسيس_سيل` | `nbconvert.preprocessors.base.Preprocessor.preprocess_cell` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_تاجريموف_تاج_احذف_بريبروسيسور` | `nbconvert.preprocessors.tagremove.TagRemovePreprocessor` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_تاجريموف_تاج_احذف_بريبروسيسور_بريبروسيس` | `nbconvert.preprocessors.tagremove.TagRemovePreprocessor.preprocess` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_تاجريموف_تاج_احذف_بريبروسيسور_بريبروسيس_سيل` | `nbconvert.preprocessors.tagremove.TagRemovePreprocessor.preprocess_cell` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_تاجريموف_تاج_احذف_بريبروسيسور_تشيك_اوتبوت_كونديتيونس` | `nbconvert.preprocessors.tagremove.TagRemovePreprocessor.check_output_conditions` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_تاجريموف_تاج_احذف_بريبروسيسور_تشيك_سيل_كونديتيونس` | `nbconvert.preprocessors.tagremove.TagRemovePreprocessor.check_cell_conditions` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_ريجيكسريموف_ريجيكس_احذف_بريبروسيسور` | `nbconvert.preprocessors.regexremove.RegexRemovePreprocessor` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_ريجيكسريموف_ريجيكس_احذف_بريبروسيسور_بريبروسيس` | `nbconvert.preprocessors.regexremove.RegexRemovePreprocessor.preprocess` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_ريجيكسريموف_ريجيكس_احذف_بريبروسيسور_تشيك_كونديتيونس` | `nbconvert.preprocessors.regexremove.RegexRemovePreprocessor.check_conditions` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_سانيتيز_سانيتيز_HTML` | `nbconvert.preprocessors.sanitize.SanitizeHTML` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_سانيتيز_سانيتيز_HTML_بريبروسيس_سيل` | `nbconvert.preprocessors.sanitize.SanitizeHTML.preprocess_cell` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_سانيتيز_سانيتيز_HTML_سانيتيز_كود_اوتبوتس` | `nbconvert.preprocessors.sanitize.SanitizeHTML.sanitize_code_outputs` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_سانيتيز_سانيتيز_HTML_سانيتيز_هتمل_تاجس` | `nbconvert.preprocessors.sanitize.SanitizeHTML.sanitize_html_tags` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_سفج_2_بدف_SVG_2_PDF_بريبروسيسور` | `nbconvert.preprocessors.svg2pdf.SVG2PDFPreprocessor` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_سفج_2_بدف_SVG_2_PDF_بريبروسيسور_كونفيرت_فيجور` | `nbconvert.preprocessors.svg2pdf.SVG2PDFPreprocessor.convert_figure` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_كسشتملهيدير_كسشتمل_هيدير_بريبروسيسور` | `nbconvert.preprocessors.csshtmlheader.CSSHTMLHeaderPreprocessor` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_كسشتملهيدير_كسشتمل_هيدير_بريبروسيسور_بريبروسيس` | `nbconvert.preprocessors.csshtmlheader.CSSHTMLHeaderPreprocessor.preprocess` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_كليراوتبوت_امسح_اوتبوت_بريبروسيسور` | `nbconvert.preprocessors.clearoutput.ClearOutputPreprocessor` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_كليراوتبوت_امسح_اوتبوت_بريبروسيسور_بريبروسيس_سيل` | `nbconvert.preprocessors.clearoutput.ClearOutputPreprocessor.preprocess_cell` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_كليرميتاداتا_امسح_ميتاداتا_بريبروسيسور` | `nbconvert.preprocessors.clearmetadata.ClearMetadataPreprocessor` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_كليرميتاداتا_امسح_ميتاداتا_بريبروسيسور_بريبروسيس` | `nbconvert.preprocessors.clearmetadata.ClearMetadataPreprocessor.preprocess` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_كليرميتاداتا_امسح_ميتاداتا_بريبروسيسور_بريبروسيس_سيل` | `nbconvert.preprocessors.clearmetadata.ClearMetadataPreprocessor.preprocess_cell` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_كليرميتاداتا_امسح_ميتاداتا_بريبروسيسور_كورينت_ماسك` | `nbconvert.preprocessors.clearmetadata.ClearMetadataPreprocessor.current_mask` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_كليرميتاداتا_امسح_ميتاداتا_بريبروسيسور_كورينت_مفتاح` | `nbconvert.preprocessors.clearmetadata.ClearMetadataPreprocessor.current_key` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_كليرميتاداتا_امسح_ميتاداتا_بريبروسيسور_نيستيد_صفّي` | `nbconvert.preprocessors.clearmetadata.ClearMetadataPreprocessor.nested_filter` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_كليرميتاداتا_امسح_ميتاداتا_بريبروسيسور_نيستيد_ماسكس` | `nbconvert.preprocessors.clearmetadata.ClearMetadataPreprocessor.nested_masks` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_كوليسيستريمس_كوليسك_ستريمس_بريبروسيسور` | `nbconvert.preprocessors.coalescestreams.CoalesceStreamsPreprocessor` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_كوليسيستريمس_كوليسك_ستريمس_بريبروسيسور_بريبروسيس_سيل` | `nbconvert.preprocessors.coalescestreams.CoalesceStreamsPreprocessor.preprocess_cell` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_كونفيرتفيجوريس_كونفيرت_فيجوريس_بريبروسيسور` | `nbconvert.preprocessors.convertfigures.ConvertFiguresPreprocessor` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_كونفيرتفيجوريس_كونفيرت_فيجوريس_بريبروسيسور_بريبروسيس_سيل` | `nbconvert.preprocessors.convertfigures.ConvertFiguresPreprocessor.preprocess_cell` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_كونفيرتفيجوريس_كونفيرت_فيجوريس_بريبروسيسور_كونفيرت_فيجور` | `nbconvert.preprocessors.convertfigures.ConvertFiguresPreprocessor.convert_figure` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_لاتيكس_لاتيكس_بريبروسيسور` | `nbconvert.preprocessors.latex.LatexPreprocessor` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_لاتيكس_لاتيكس_بريبروسيسور_بريبروسيس` | `nbconvert.preprocessors.latex.LatexPreprocessor.preprocess` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_هيغليغتماجيكس_هيغليغت_ماجيكس_بريبروسيسور` | `nbconvert.preprocessors.highlightmagics.HighlightMagicsPreprocessor` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_هيغليغتماجيكس_هيغليغت_ماجيكس_بريبروسيسور_بريبروسيس_سيل` | `nbconvert.preprocessors.highlightmagics.HighlightMagicsPreprocessor.preprocess_cell` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_هيغليغتماجيكس_هيغليغت_ماجيكس_بريبروسيسور_وهيتش_ماجيك_لانجواج` | `nbconvert.preprocessors.highlightmagics.HighlightMagicsPreprocessor.which_magic_language` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_يكستراكتاتاتشمينتس_يكستراكت_اتاتشمينتس_بريبروسيسور` | `nbconvert.preprocessors.extractattachments.ExtractAttachmentsPreprocessor` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_يكستراكتاتاتشمينتس_يكستراكت_اتاتشمينتس_بريبروسيسور_بريبروسيس` | `nbconvert.preprocessors.extractattachments.ExtractAttachmentsPreprocessor.preprocess` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_يكستراكتاتاتشمينتس_يكستراكت_اتاتشمينتس_بريبروسيسور_بريبروسيس_سيل` | `nbconvert.preprocessors.extractattachments.ExtractAttachmentsPreprocessor.preprocess_cell` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_يكستراكتاوتبوت_بلاتفورم_وتف_8_ينكود` | `nbconvert.preprocessors.extractoutput.platform_utf_8_encode` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_يكستراكتاوتبوت_جويس_يكستينسيون_ويثاوت_جب` | `nbconvert.preprocessors.extractoutput.guess_extension_without_jpe` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_يكستراكتاوتبوت_يكستراكت_اوتبوت_بريبروسيسور` | `nbconvert.preprocessors.extractoutput.ExtractOutputPreprocessor` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_يكستراكتاوتبوت_يكستراكت_اوتبوت_بريبروسيسور_بريبروسيس_سيل` | `nbconvert.preprocessors.extractoutput.ExtractOutputPreprocessor.preprocess_cell` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_يكسيكوت_يكسيكوت_بريبروسيسور` | `nbconvert.preprocessors.execute.ExecutePreprocessor` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_يكسيكوت_يكسيكوت_بريبروسيسور_بريبروسيس` | `nbconvert.preprocessors.execute.ExecutePreprocessor.preprocess` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_يكسيكوت_يكسيكوت_بريبروسيسور_بريبروسيس_سيل` | `nbconvert.preprocessors.execute.ExecutePreprocessor.preprocess_cell` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_يكسيكوت_يكسيكوتينب` | `nbconvert.preprocessors.execute.executenb` | دالة |
| `إن_بي_كونفرت_بوستبروسيسورس_أساس_بوست_بروسيسور_أساس` | `nbconvert.postprocessors.base.PostProcessorBase` | دالة |
| `إن_بي_كونفرت_بوستبروسيسورس_أساس_بوست_بروسيسور_أساس_بوستبروسيس` | `nbconvert.postprocessors.base.PostProcessorBase.postprocess` | دالة |
| `إن_بي_كونفرت_بوستبروسيسورس_سيرف_بروكسي_هاندلير` | `nbconvert.postprocessors.serve.ProxyHandler` | دالة |
| `إن_بي_كونفرت_بوستبروسيسورس_سيرف_بروكسي_هاندلير_جلب` | `nbconvert.postprocessors.serve.ProxyHandler.get` | دالة |
| `إن_بي_كونفرت_بوستبروسيسورس_سيرف_سيرف_بوست_بروسيسور` | `nbconvert.postprocessors.serve.ServePostProcessor` | دالة |
| `إن_بي_كونفرت_بوستبروسيسورس_سيرف_سيرف_بوست_بروسيسور_بوستبروسيس` | `nbconvert.postprocessors.serve.ServePostProcessor.postprocess` | دالة |
| `إن_بي_كونفرت_بوستبروسيسورس_سيرف_مين` | `nbconvert.postprocessors.serve.main` | دالة |
| `إن_بي_كونفرت_فيلتيرس_انسي_انسي_2_لاتيكس` | `nbconvert.filters.ansi.ansi2latex` | دالة |
| `إن_بي_كونفرت_فيلتيرس_انسي_انسي_2_هتمل` | `nbconvert.filters.ansi.ansi2html` | دالة |
| `إن_بي_كونفرت_فيلتيرس_انسي_ستريب_انسي` | `nbconvert.filters.ansi.strip_ansi` | دالة |
| `إن_بي_كونفرت_فيلتيرس_باندوك_كونفيرت_باندوك` | `nbconvert.filters.pandoc.convert_pandoc` | دالة |
| `إن_بي_كونفرت_فيلتيرس_باندوك_كونفيرت_يكسبليسيتلي_ريلاتيف_باثس` | `nbconvert.filters.pandoc.ConvertExplicitlyRelativePaths` | دالة |
| `إن_بي_كونفرت_فيلتيرس_باندوك_كونفيرت_يكسبليسيتلي_ريلاتيف_باثس_اكتيون` | `nbconvert.filters.pandoc.ConvertExplicitlyRelativePaths.action` | دالة |
| `إن_بي_كونفرت_فيلتيرس_داتاتيبيفيلتير_بيانات_نوع_صفّي` | `nbconvert.filters.datatypefilter.DataTypeFilter` | دالة |
| `إن_بي_كونفرت_فيلتيرس_سترينجس_أضف_انتشور` | `nbconvert.filters.strings.add_anchor` | دالة |
| `إن_بي_كونفرت_فيلتيرس_سترينجس_أضف_برومبتس` | `nbconvert.filters.strings.add_prompts` | دالة |
| `إن_بي_كونفرت_فيلتيرس_سترينجس_اسي_فقط` | `nbconvert.filters.strings.ascii_only` | دالة |
| `إن_بي_كونفرت_فيلتيرس_سترينجس_بريفينت_قائمة_بلوكس` | `nbconvert.filters.strings.prevent_list_blocks` | دالة |
| `إن_بي_كونفرت_فيلتيرس_سترينجس_بوسيكس_مسار` | `nbconvert.filters.strings.posix_path` | دالة |
| `إن_بي_كونفرت_فيلتيرس_سترينجس_جلب_أسطر` | `nbconvert.filters.strings.get_lines` | دالة |
| `إن_بي_كونفرت_فيلتيرس_سترينجس_ستريب_تريلينج_نيولين` | `nbconvert.filters.strings.strip_trailing_newline` | دالة |
| `إن_بي_كونفرت_فيلتيرس_سترينجس_ستريب_دولارس` | `nbconvert.filters.strings.strip_dollars` | دالة |
| `إن_بي_كونفرت_فيلتيرس_سترينجس_ستريب_فيليس_بريفيكس` | `nbconvert.filters.strings.strip_files_prefix` | دالة |
| `إن_بي_كونفرت_فيلتيرس_سترينجس_كلين_هتمل` | `nbconvert.filters.strings.clean_html` | دالة |
| `إن_بي_كونفرت_فيلتيرس_سترينجس_كومينت_أسطر` | `nbconvert.filters.strings.comment_lines` | دالة |
| `إن_بي_كونفرت_فيلتيرس_سترينجس_مسار_2_ورل` | `nbconvert.filters.strings.path2url` | دالة |
| `إن_بي_كونفرت_فيلتيرس_سترينجس_نص_أساس_64` | `nbconvert.filters.strings.text_base64` | دالة |
| `إن_بي_كونفرت_فيلتيرس_سترينجس_هتمل_2_نص` | `nbconvert.filters.strings.html2text` | دالة |
| `إن_بي_كونفرت_فيلتيرس_سترينجس_وراب_نص` | `nbconvert.filters.strings.wrap_text` | دالة |
| `إن_بي_كونفرت_فيلتيرس_سترينجس_يبيثون_2_بيثون` | `nbconvert.filters.strings.ipython2python` | دالة |
| `إن_بي_كونفرت_فيلتيرس_سيتاتيون_سيتاتيون_2_لاتيكس` | `nbconvert.filters.citation.citation2latex` | دالة |
| `إن_بي_كونفرت_فيلتيرس_سيتاتيون_سيتاتيون_بارسير` | `nbconvert.filters.citation.CitationParser` | دالة |
| `إن_بي_كونفرت_فيلتيرس_سيتاتيون_سيتاتيون_بارسير_جلب_وفسيت` | `nbconvert.filters.citation.CitationParser.get_offset` | دالة |
| `إن_بي_كونفرت_فيلتيرس_سيتاتيون_سيتاتيون_بارسير_فيد` | `nbconvert.filters.citation.CitationParser.feed` | دالة |
| `إن_بي_كونفرت_فيلتيرس_سيتاتيون_سيتاتيون_بارسير_هاندل_ستارتاج` | `nbconvert.filters.citation.CitationParser.handle_starttag` | دالة |
| `إن_بي_كونفرت_فيلتيرس_سيتاتيون_سيتاتيون_بارسير_هاندل_يندتاج` | `nbconvert.filters.citation.CitationParser.handle_endtag` | دالة |
| `إن_بي_كونفرت_فيلتيرس_صفّي_لينكس_ريسولف_ريفيرينسيس` | `nbconvert.filters.filter_links.resolve_references` | دالة |
| `إن_بي_كونفرت_فيلتيرس_صفّي_لينكس_ريسولف_واحد_ريفيرينك` | `nbconvert.filters.filter_links.resolve_one_reference` | دالة |
| `إن_بي_كونفرت_فيلتيرس_لاتيكس_يسكاب_لاتيكس` | `nbconvert.filters.latex.escape_latex` | دالة |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ماركدون_2_اسيدوك` | `nbconvert.filters.markdown.markdown2asciidoc` | دالة |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ماركدون_2_رست` | `nbconvert.filters.markdown.markdown2rst` | دالة |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ماركدون_2_لاتيكس` | `nbconvert.filters.markdown.markdown2latex` | دالة |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ماركدون_2_هتمل_باندوك` | `nbconvert.filters.markdown.markdown2html_pandoc` | دالة |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_I_بيثون_رينديرير` | `nbconvert.filters.markdown_mistune.IPythonRenderer` | دالة |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_I_بيثون_رينديرير_بلوك_كود` | `nbconvert.filters.markdown_mistune.IPythonRenderer.block_code` | دالة |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_I_بيثون_رينديرير_بلوك_ماث` | `nbconvert.filters.markdown_mistune.IPythonRenderer.block_math` | دالة |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_I_بيثون_رينديرير_بلوك_ميرميدجس` | `nbconvert.filters.markdown_mistune.IPythonRenderer.block_mermaidjs` | دالة |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_I_بيثون_رينديرير_بلوك_هتمل` | `nbconvert.filters.markdown_mistune.IPythonRenderer.block_html` | دالة |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_I_بيثون_رينديرير_لاتيكس_ينفيرونمينت` | `nbconvert.filters.markdown_mistune.IPythonRenderer.latex_environment` | دالة |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_I_بيثون_رينديرير_مولتيلين_ماث` | `nbconvert.filters.markdown_mistune.IPythonRenderer.multiline_math` | دالة |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_I_بيثون_رينديرير_هيدينج` | `nbconvert.filters.markdown_mistune.IPythonRenderer.heading` | دالة |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_I_بيثون_رينديرير_يسكاب_هتمل` | `nbconvert.filters.markdown_mistune.IPythonRenderer.escape_html` | دالة |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_I_بيثون_رينديرير_يماج` | `nbconvert.filters.markdown_mistune.IPythonRenderer.image` | دالة |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_I_بيثون_رينديرير_ينلين_ماث` | `nbconvert.filters.markdown_mistune.IPythonRenderer.inline_math` | دالة |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_I_بيثون_رينديرير_ينلين_هتمل` | `nbconvert.filters.markdown_mistune.IPythonRenderer.inline_html` | دالة |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_ماث_بلوك_بارسير` | `nbconvert.filters.markdown_mistune.MathBlockParser` | دالة |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_ماث_بلوك_بارسير_بارس_مولتيلين_ماث` | `nbconvert.filters.markdown_mistune.MathBlockParser.parse_multiline_math` | دالة |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_ماث_ينلين_بارسير` | `nbconvert.filters.markdown_mistune.MathInlineParser` | دالة |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_ماث_ينلين_بارسير_بارس_بلوك_ماث_تيكس` | `nbconvert.filters.markdown_mistune.MathInlineParser.parse_block_math_tex` | دالة |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_ماث_ينلين_بارسير_بارس_بلوك_ماث_لاتيكس` | `nbconvert.filters.markdown_mistune.MathInlineParser.parse_block_math_latex` | دالة |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_ماث_ينلين_بارسير_بارس_لاتيكس_ينفيرونمينت` | `nbconvert.filters.markdown_mistune.MathInlineParser.parse_latex_environment` | دالة |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_ماث_ينلين_بارسير_بارس_ينلين_ماث_تيكس` | `nbconvert.filters.markdown_mistune.MathInlineParser.parse_inline_math_tex` | دالة |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_ماث_ينلين_بارسير_بارس_ينلين_ماث_لاتيكس` | `nbconvert.filters.markdown_mistune.MathInlineParser.parse_inline_math_latex` | دالة |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_ماركدون_2_هتمل_ميستون` | `nbconvert.filters.markdown_mistune.markdown2html_mistune` | دالة |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_ماركدون_ويث_ماث` | `nbconvert.filters.markdown_mistune.MarkdownWithMath` | دالة |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_ماركدون_ويث_ماث_ريندير` | `nbconvert.filters.markdown_mistune.MarkdownWithMath.render` | دالة |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_ينفاليد_نوتيبوك` | `nbconvert.filters.markdown_mistune.InvalidNotebook` | دالة |
| `إن_بي_كونفرت_فيلتيرس_ميتاداتا_جلب_ميتاداتا` | `nbconvert.filters.metadata.get_metadata` | دالة |
| `إن_بي_كونفرت_فيلتيرس_هيغليغت_هيغليغت_2_HTML` | `nbconvert.filters.highlight.Highlight2HTML` | دالة |
| `إن_بي_كونفرت_فيلتيرس_هيغليغت_هيغليغت_2_لاتيكس` | `nbconvert.filters.highlight.Highlight2Latex` | دالة |
| `إن_بي_كونفرت_فيلتيرس_ويدجيتسداتاتيبيفيلتير_ويدجيتس_بيانات_نوع_صفّي` | `nbconvert.filters.widgetsdatatypefilter.WidgetsDataTypeFilter` | دالة |
| `إن_بي_كونفرت_نبكونفيرتاب_دوتيد_ور_لاشيء` | `nbconvert.nbconvertapp.DottedOrNone` | دالة |
| `إن_بي_كونفرت_نبكونفيرتاب_دوتيد_ور_لاشيء_فاليدات` | `nbconvert.nbconvertapp.DottedOrNone.validate` | دالة |
| `إن_بي_كونفرت_نبكونفيرتاب_ديجافو_اب` | `nbconvert.nbconvertapp.DejavuApp` | دالة |
| `إن_بي_كونفرت_نبكونفيرتاب_ديجافو_اب_ينيتياليز` | `nbconvert.nbconvertapp.DejavuApp.initialize` | دالة |
| `إن_بي_كونفرت_نبكونفيرتاب_نب_كونفيرت_اب` | `nbconvert.nbconvertapp.NbConvertApp` | دالة |
| `إن_بي_كونفرت_نبكونفيرتاب_نب_كونفيرت_اب_اكتب_سينجل_نوتيبوك` | `nbconvert.nbconvertapp.NbConvertApp.write_single_notebook` | دالة |
| `إن_بي_كونفرت_نبكونفيرتاب_نب_كونفيرت_اب_بدء` | `nbconvert.nbconvertapp.NbConvertApp.start` | دالة |
| `إن_بي_كونفرت_نبكونفيرتاب_نب_كونفيرت_اب_بوستبروسيس_سينجل_نوتيبوك` | `nbconvert.nbconvertapp.NbConvertApp.postprocess_single_notebook` | دالة |
| `إن_بي_كونفرت_نبكونفيرتاب_نب_كونفيرت_اب_دوكومينت_إعداد_خيارات` | `nbconvert.nbconvertapp.NbConvertApp.document_config_options` | دالة |
| `إن_بي_كونفرت_نبكونفيرتاب_نب_كونفيرت_اب_دوكومينت_الياس_هيلب` | `nbconvert.nbconvertapp.NbConvertApp.document_alias_help` | دالة |
| `إن_بي_كونفرت_نبكونفيرتاب_نب_كونفيرت_اب_دوكومينت_علم_هيلب` | `nbconvert.nbconvertapp.NbConvertApp.document_flag_help` | دالة |
| `إن_بي_كونفرت_نبكونفيرتاب_نب_كونفيرت_اب_كونفيرت_سينجل_نوتيبوك` | `nbconvert.nbconvertapp.NbConvertApp.convert_single_notebook` | دالة |
| `إن_بي_كونفرت_نبكونفيرتاب_نب_كونفيرت_اب_كونفيرت_نوتيبوكس` | `nbconvert.nbconvertapp.NbConvertApp.convert_notebooks` | دالة |
| `إن_بي_كونفرت_نبكونفيرتاب_نب_كونفيرت_اب_يكسبورت_سينجل_نوتيبوك` | `nbconvert.nbconvertapp.NbConvertApp.export_single_notebook` | دالة |
| `إن_بي_كونفرت_نبكونفيرتاب_نب_كونفيرت_اب_ينيت_بوستبروسيسور` | `nbconvert.nbconvertapp.NbConvertApp.init_postprocessor` | دالة |
| `إن_بي_كونفرت_نبكونفيرتاب_نب_كونفيرت_اب_ينيت_سيسباث` | `nbconvert.nbconvertapp.NbConvertApp.init_syspath` | دالة |
| `إن_بي_كونفرت_نبكونفيرتاب_نب_كونفيرت_اب_ينيت_سينجل_نوتيبوك_ريساورسيس` | `nbconvert.nbconvertapp.NbConvertApp.init_single_notebook_resources` | دالة |
| `إن_بي_كونفرت_نبكونفيرتاب_نب_كونفيرت_اب_ينيت_نوتيبوكس` | `nbconvert.nbconvertapp.NbConvertApp.init_notebooks` | دالة |
| `إن_بي_كونفرت_نبكونفيرتاب_نب_كونفيرت_اب_ينيت_وريتير` | `nbconvert.nbconvertapp.NbConvertApp.init_writer` | دالة |
| `إن_بي_كونفرت_نبكونفيرتاب_نب_كونفيرت_اب_ينيتياليز` | `nbconvert.nbconvertapp.NbConvertApp.initialize` | دالة |
| `إن_بي_كونفرت_وتيلس_أساس_نب_كونفيرت_أساس` | `nbconvert.utils.base.NbConvertBase` | دالة |
| `إن_بي_كونفرت_وتيلس_باندوك_باندوك` | `nbconvert.utils.pandoc.pandoc` | دالة |
| `إن_بي_كونفرت_وتيلس_باندوك_باندوك_ميسينج` | `nbconvert.utils.pandoc.PandocMissing` | دالة |
| `إن_بي_كونفرت_وتيلس_باندوك_تشيك_باندوك_فيرسيون` | `nbconvert.utils.pandoc.check_pandoc_version` | دالة |
| `إن_بي_كونفرت_وتيلس_باندوك_جلب_باندوك_فيرسيون` | `nbconvert.utils.pandoc.get_pandoc_version` | دالة |
| `إن_بي_كونفرت_وتيلس_باندوك_كلين_ذاكرة_مؤقتة` | `nbconvert.utils.pandoc.clean_cache` | دالة |
| `إن_بي_كونفرت_وتيلس_فيرسيون_تشيك_فيرسيون` | `nbconvert.utils.version.check_version` | دالة |
| `إن_بي_كونفرت_وتيلس_نص_يندينت` | `nbconvert.utils.text.indent` | دالة |
| `إن_بي_كونفرت_وتيلس_يكسيبتيونس_كونفيرسيون_استثناء` | `nbconvert.utils.exceptions.ConversionException` | دالة |
| `إن_بي_كونفرت_وتيلس_يو_فورمات_ساف_قاموس` | `nbconvert.utils.io.FormatSafeDict` | دالة |
| `إن_بي_كونفرت_وتيلس_يو_لينك` | `nbconvert.utils.io.link` | دالة |
| `إن_بي_كونفرت_وتيلس_يو_لينك_ور_انسخ` | `nbconvert.utils.io.link_or_copy` | دالة |
| `إن_بي_كونفرت_وتيلس_يو_ونيكود_ستد_تدفق` | `nbconvert.utils.io.unicode_std_stream` | دالة |
| `إن_بي_كونفرت_وتيلس_يو_ونيكود_ستدين_تدفق` | `nbconvert.utils.io.unicode_stdin_stream` | دالة |
| `إن_بي_كونفرت_وريتيرس_أساس_وريتير_أساس` | `nbconvert.writers.base.WriterBase` | دالة |
| `إن_بي_كونفرت_وريتيرس_أساس_وريتير_أساس_اكتب` | `nbconvert.writers.base.WriterBase.write` | دالة |
| `إن_بي_كونفرت_وريتيرس_ديبوج_ديبوج_وريتير` | `nbconvert.writers.debug.DebugWriter` | دالة |
| `إن_بي_كونفرت_وريتيرس_ديبوج_ديبوج_وريتير_اكتب` | `nbconvert.writers.debug.DebugWriter.write` | دالة |
| `إن_بي_كونفرت_وريتيرس_ستداوت_ستداوت_وريتير` | `nbconvert.writers.stdout.StdoutWriter` | دالة |
| `إن_بي_كونفرت_وريتيرس_ستداوت_ستداوت_وريتير_اكتب` | `nbconvert.writers.stdout.StdoutWriter.write` | دالة |
| `إن_بي_كونفرت_وريتيرس_فيليس_فيليس_وريتير` | `nbconvert.writers.files.FilesWriter` | دالة |
| `إن_بي_كونفرت_وريتيرس_فيليس_فيليس_وريتير_اكتب` | `nbconvert.writers.files.FilesWriter.write` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_أساس_جلب_يكسبورت_ناميس` | `nbconvert.exporters.base.get_export_names` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_أساس_جلب_يكسبورتير` | `nbconvert.exporters.base.get_exporter` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_أساس_يكسبورت` | `nbconvert.exporters.base.export` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_أساس_يكسبورتير_اسم_خطأ` | `nbconvert.exporters.base.ExporterNameError` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_أساس_يكسبورتير_ديسابليد_خطأ` | `nbconvert.exporters.base.ExporterDisabledError` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_اسيدوك_ASCII_دوك_يكسبورتير` | `nbconvert.exporters.asciidoc.ASCIIDocExporter` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_بدف_PDF_يكسبورتير` | `nbconvert.exporters.pdf.PDFExporter` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_بدف_PDF_يكسبورتير_شغّل_بيب` | `nbconvert.exporters.pdf.PDFExporter.run_bib` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_بدف_PDF_يكسبورتير_شغّل_كوماند` | `nbconvert.exporters.pdf.PDFExporter.run_command` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_بدف_PDF_يكسبورتير_شغّل_لاتيكس` | `nbconvert.exporters.pdf.PDFExporter.run_latex` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_بدف_PDF_يكسبورتير_فروم_نوتيبوك_نود` | `nbconvert.exporters.pdf.PDFExporter.from_notebook_node` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_بدف_بريبيند_إلى_ينف_سيرتش_مسار` | `nbconvert.exporters.pdf.prepend_to_env_search_path` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_بدف_لاتيكس_فيليد` | `nbconvert.exporters.pdf.LatexFailed` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_بيثون_بيثون_يكسبورتير` | `nbconvert.exporters.python.PythonExporter` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_تيمبلاتيكسبورتير_تيمبلات_يكسبورتير` | `nbconvert.exporters.templateexporter.TemplateExporter` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_تيمبلاتيكسبورتير_تيمبلات_يكسبورتير_افتراضي_فيلتيرس` | `nbconvert.exporters.templateexporter.TemplateExporter.default_filters` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_تيمبلاتيكسبورتير_تيمبلات_يكسبورتير_جلب_بريفيكس_روت_ديرس` | `nbconvert.exporters.templateexporter.TemplateExporter.get_prefix_root_dirs` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_تيمبلاتيكسبورتير_تيمبلات_يكسبورتير_جلب_تيمبلات_ناميس` | `nbconvert.exporters.templateexporter.TemplateExporter.get_template_names` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_تيمبلاتيكسبورتير_تيمبلات_يكسبورتير_جلب_كومباتيبيليتي_أساس_تيمبلات_كونف` | `nbconvert.exporters.templateexporter.TemplateExporter.get_compatibility_base_template_conf` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_تيمبلاتيكسبورتير_تيمبلات_يكسبورتير_ريجيستير_صفّي` | `nbconvert.exporters.templateexporter.TemplateExporter.register_filter` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_تيمبلاتيكسبورتير_تيمبلات_يكسبورتير_فروم_فيلينام` | `nbconvert.exporters.templateexporter.TemplateExporter.from_filename` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_تيمبلاتيكسبورتير_تيمبلات_يكسبورتير_فروم_ملف` | `nbconvert.exporters.templateexporter.TemplateExporter.from_file` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_تيمبلاتيكسبورتير_تيمبلات_يكسبورتير_فروم_نوتيبوك_نود` | `nbconvert.exporters.templateexporter.TemplateExporter.from_notebook_node` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_تيمبلاتيكسبورتير_ديبريكاتيد` | `nbconvert.exporters.templateexporter.deprecated` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_تيمبلاتيكسبورتير_ريكورسيف_حدّث` | `nbconvert.exporters.templateexporter.recursive_update` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_تيمبلاتيكسبورتير_يكستينسيون_توليرانت_لودير` | `nbconvert.exporters.templateexporter.ExtensionTolerantLoader` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_تيمبلاتيكسبورتير_يكستينسيون_توليرانت_لودير_جلب_ساورك` | `nbconvert.exporters.templateexporter.ExtensionTolerantLoader.get_source` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_تيمبلاتيكسبورتير_يكستينسيون_توليرانت_لودير_قائمة_تيمبلاتيس` | `nbconvert.exporters.templateexporter.ExtensionTolerantLoader.list_templates` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_رست_RST_يكسبورتير` | `nbconvert.exporters.rst.RSTExporter` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_رست_RST_يكسبورتير_افتراضي_فيلتيرس` | `nbconvert.exporters.rst.RSTExporter.default_filters` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_سكريبت_سكريبت_يكسبورتير` | `nbconvert.exporters.script.ScriptExporter` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_سكريبت_سكريبت_يكسبورتير_فروم_نوتيبوك_نود` | `nbconvert.exporters.script.ScriptExporter.from_notebook_node` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_سليديس_سليديس_يكسبورتير` | `nbconvert.exporters.slides.SlidesExporter` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_قت_يكسبورتير_قت_يكسبورتير` | `nbconvert.exporters.qt_exporter.QtExporter` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_قت_يكسبورتير_قت_يكسبورتير_فروم_نوتيبوك_نود` | `nbconvert.exporters.qt_exporter.QtExporter.from_notebook_node` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_قتبدف_قت_PDF_يكسبورتير` | `nbconvert.exporters.qtpdf.QtPDFExporter` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_قتبنج_قت_PNG_يكسبورتير` | `nbconvert.exporters.qtpng.QtPNGExporter` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_لاتيكس_لاتيكس_يكسبورتير` | `nbconvert.exporters.latex.LatexExporter` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_لاتيكس_لاتيكس_يكسبورتير_افتراضي_فيلتيرس` | `nbconvert.exporters.latex.LatexExporter.default_filters` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_لاتيكس_لاتيكس_يكسبورتير_فروم_نوتيبوك_نود` | `nbconvert.exporters.latex.LatexExporter.from_notebook_node` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_ماركدون_ماركدون_يكسبورتير` | `nbconvert.exporters.markdown.MarkdownExporter` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_نوتيبوك_نوتيبوك_يكسبورتير` | `nbconvert.exporters.notebook.NotebookExporter` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_نوتيبوك_نوتيبوك_يكسبورتير_فروم_نوتيبوك_نود` | `nbconvert.exporters.notebook.NotebookExporter.from_notebook_node` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_هتمل_HTML_يكسبورتير` | `nbconvert.exporters.html.HTMLExporter` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_هتمل_HTML_يكسبورتير_افتراضي_فيلتيرس` | `nbconvert.exporters.html.HTMLExporter.default_filters` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_هتمل_HTML_يكسبورتير_فروم_نوتيبوك_نود` | `nbconvert.exporters.html.HTMLExporter.from_notebook_node` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_هتمل_HTML_يكسبورتير_ماركدون_2_هتمل` | `nbconvert.exporters.html.HTMLExporter.markdown2html` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_هتمل_جد_لاب_ثيم` | `nbconvert.exporters.html.find_lab_theme` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_ويبدف_ويب_PDF_يكسبورتير` | `nbconvert.exporters.webpdf.WebPDFExporter` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_ويبدف_ويب_PDF_يكسبورتير_شغّل_بليوريغت` | `nbconvert.exporters.webpdf.WebPDFExporter.run_playwright` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_ويبدف_ويب_PDF_يكسبورتير_فروم_نوتيبوك_نود` | `nbconvert.exporters.webpdf.WebPDFExporter.from_notebook_node` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_يكسبورتير_ريساورسيس_قاموس` | `nbconvert.exporters.exporter.ResourcesDict` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_يكسبورتير_فيلينام_يكستينسيون` | `nbconvert.exporters.exporter.FilenameExtension` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_يكسبورتير_فيلينام_يكستينسيون_فاليدات` | `nbconvert.exporters.exporter.FilenameExtension.validate` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_يكسبورتير_يكسبورتير` | `nbconvert.exporters.exporter.Exporter` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_يكسبورتير_يكسبورتير_ريجيستير_بريبروسيسور` | `nbconvert.exporters.exporter.Exporter.register_preprocessor` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_يكسبورتير_يكسبورتير_فروم_فيلينام` | `nbconvert.exporters.exporter.Exporter.from_filename` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_يكسبورتير_يكسبورتير_فروم_ملف` | `nbconvert.exporters.exporter.Exporter.from_file` | دالة |
| `إن_بي_كونفرت_يكسبورتيرس_يكسبورتير_يكسبورتير_فروم_نوتيبوك_نود` | `nbconvert.exporters.exporter.Exporter.from_notebook_node` | دالة |
| `إن_بي_كونفرت_بريبروسيسورس_سفج_2_بدف_ينكسكاب_APP` | `nbconvert.preprocessors.svg2pdf.INKSCAPE_APP` | ثابت |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_TYPE_تشيكينج` | `nbconvert.filters.markdown_mistune.TYPE_CHECKING` | ثابت |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_ماث_بلوك_بارسير_ATX_هيدينج_ويثاوت_ليدينج_سباسيس` | `nbconvert.filters.markdown_mistune.MathBlockParser.ATX_HEADING_WITHOUT_LEADING_SPACES` | ثابت |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_ماث_بلوك_بارسير_مولتيلين_MATH` | `nbconvert.filters.markdown_mistune.MathBlockParser.MULTILINE_MATH` | ثابت |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_ماث_ينلين_بارسير_BLOCK_MATH_LATEX` | `nbconvert.filters.markdown_mistune.MathInlineParser.BLOCK_MATH_LATEX` | ثابت |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_ماث_ينلين_بارسير_BLOCK_MATH_TEX` | `nbconvert.filters.markdown_mistune.MathInlineParser.BLOCK_MATH_TEX` | ثابت |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_ماث_ينلين_بارسير_LATEX_ينفيرونمينت` | `nbconvert.filters.markdown_mistune.MathInlineParser.LATEX_ENVIRONMENT` | ثابت |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_ماث_ينلين_بارسير_ينلين_MATH_LATEX` | `nbconvert.filters.markdown_mistune.MathInlineParser.INLINE_MATH_LATEX` | ثابت |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_ماث_ينلين_بارسير_ينلين_MATH_TEX` | `nbconvert.filters.markdown_mistune.MathInlineParser.INLINE_MATH_TEX` | ثابت |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_ميستون_V3` | `nbconvert.filters.markdown_mistune.MISTUNE_V3` | ثابت |
| `إن_بي_كونفرت_فيلتيرس_ماركدون_ميستون_ميستون_V3_ATX` | `nbconvert.filters.markdown_mistune.MISTUNE_V3_ATX` | ثابت |
| `إن_بي_كونفرت_فيلتيرس_ويدجيتسداتاتيبيفيلتير_ويدجيت_STATE_ميميتيب` | `nbconvert.filters.widgetsdatatypefilter.WIDGET_STATE_MIMETYPE` | ثابت |
| `إن_بي_كونفرت_فيلتيرس_ويدجيتسداتاتيبيفيلتير_ويدجيت_VIEW_ميميتيب` | `nbconvert.filters.widgetsdatatypefilter.WIDGET_VIEW_MIMETYPE` | ثابت |
| `إن_بي_كونفرت_وتيلس_يو_ينولينك` | `nbconvert.utils.io.ENOLINK` | ثابت |
| `إن_بي_كونفرت_يكسبورتيرس_تيمبلاتيكسبورتير_DEV_MODE` | `nbconvert.exporters.templateexporter.DEV_MODE` | ثابت |
| `إن_بي_كونفرت_يكسبورتيرس_تيمبلاتيكسبورتير_ROOT` | `nbconvert.exporters.templateexporter.ROOT` | ثابت |
| `إن_بي_كونفرت_يكسبورتيرس_قت_سكرينشوت_QT_ينستاليد` | `nbconvert.exporters.qt_screenshot.QT_INSTALLED` | ثابت |
| `إن_بي_كونفرت_يكسبورتيرس_ويبدف_IS_نوافذ` | `nbconvert.exporters.webpdf.IS_WINDOWS` | ثابت |
| `إن_بي_كونفرت_يكسبورتيرس_ويبدف_بليوريغت_ينستاليد` | `nbconvert.exporters.webpdf.PLAYWRIGHT_INSTALLED` | ثابت |
