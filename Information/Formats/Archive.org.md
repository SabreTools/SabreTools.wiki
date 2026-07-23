# Archive.org Format

[Archive.org](https://archive.org/) is a well-known and respected digital library for almost everything that you could possibly think of. Each of the uploads includes an XML file list that has a lot of the same information that can be found in other DAT formats, including size and hashes.

## Example

This is an example file that contains one variant of the `file` element that actually includes hashes. Not all elements include hashes and not all tags are used in each `file` type. Unfortunately, there are no indicators of the "type" of `file` outside of the contents.

    <?xml version="1.0" encoding="utf-8"?>
    <files>
        <file name="rom.bin" source="original">
            <mtime>1621688177</mtime>
            <size>1024</size>
            <md5>c41d8cd98f00b204e9800998ecf8427e</md5>
            <crc32>deadbeef</crc32>
            <sha1>ca39a3ee5e6b4b0d3255bfef95601890afd80709</sha1>
            <format>Unknown</format>
            <original>rom2.bin</original>
            <rotation>0</rotation>
            <summation>md5</summation>
        </file>
    </files>

## Document Type Definition (DTD)

This is a full DTD based on research into the format. As far as I am aware, there is no official DTD or XSD available.

    <!DOCTYPE archive [
    <!ELEMENT files (file+)>
        <!ELEMENT file (name?, source?, btih?, mtime?, size?, md5?, crc32?, sha1?, filecount?, format?, original?, summation?, matrix_number?, collection-catalog-number?, publisher?, comment?, asr_detected_lang?, asr_detected_lang_conf?, asr_transcribed_lang?, whisper_asr_module_version?, whisper_model_hash?, whisper_model_name?, whisper_version?, cloth_cover_detection_module_version?, hocr_char_to_word_hocr_version?, hocr_char_to_word_module_version?, hocr_fts_text_hocr_version?, hocr_fts_text_module_version?, hocr_pageindex_hocr_version?, hocr_pageindex_module_version?, ocr?, ocr_converted?, ocr_detected_lang?, ocr_detected_lang_conf?, ocr_detected_script?, ocr_detected_script_conf?, ocr_module_version?, ocr_parameters?, pdf_module_version?, word_conf_0_10?, word_conf_11_20?, word_conf_21_30?, word_conf_31_40?, word_conf_41_50?, word_conf_51_60?, word_conf_61_70?, word_conf_71_80?, word_conf_81_90?, word_conf_91_100?, album?, artist?, bitrate?, creator?, height?, length?, preview-image?, rotation?, title?, track?, width?)>
            <!ELEMENT name (#CDATA)>
            <!ELEMENT source (#CDATA)>
            <!ELEMENT btih (#CDATA)>
            <!ELEMENT mtime (#CDATA)>
            <!ELEMENT size (#CDATA)>
            <!ELEMENT md5 (#CDATA)>
            <!ELEMENT crc32 (#CDATA)>
            <!ELEMENT sha1 (#CDATA)>
            <!ELEMENT filecount (#CDATA)>
            <!ELEMENT format (#CDATA)>
            <!ELEMENT original (#CDATA)>
            <!ELEMENT summation (#CDATA)>
            <!ELEMENT matrix_number (#CDATA)>
            <!ELEMENT collection-catalog-number (#CDATA)>
            <!ELEMENT publisher (#CDATA)>
            <!ELEMENT comment (#CDATA)>
            <!ELEMENT asr_detected_lang (#CDATA)>
            <!ELEMENT asr_detected_lang_conf (#CDATA)>
            <!ELEMENT asr_transcribed_lang (#CDATA)>
            <!ELEMENT whisper_asr_module_version (#CDATA)>
            <!ELEMENT whisper_model_hash (#CDATA)>
            <!ELEMENT whisper_model_name (#CDATA)>
            <!ELEMENT whisper_version (#CDATA)>
            <!ELEMENT cloth_cover_detection_module_version (#CDATA)>
            <!ELEMENT hocr_char_to_word_hocr_version (#CDATA)>
            <!ELEMENT hocr_char_to_word_module_version (#CDATA)>
            <!ELEMENT hocr_fts_text_hocr_version (#CDATA)>
            <!ELEMENT hocr_fts_text_module_version (#CDATA)>
            <!ELEMENT hocr_pageindex_hocr_version (#CDATA)>
            <!ELEMENT hocr_pageindex_module_version (#CDATA)>
            <!ELEMENT ocr (#CDATA)>
            <!ELEMENT ocr_converted (#CDATA)>
            <!ELEMENT ocr_detected_lang (#CDATA)>
            <!ELEMENT ocr_detected_lang_conf (#CDATA)>
            <!ELEMENT ocr_detected_script (#CDATA)>
            <!ELEMENT ocr_detected_script_conf (#CDATA)>
            <!ELEMENT ocr_module_version (#CDATA)>
            <!ELEMENT ocr_parameters (#CDATA)>
            <!ELEMENT pdf_module_version (#CDATA)>
            <!ELEMENT word_conf_0_10 (#CDATA)>
            <!ELEMENT word_conf_11_20 (#CDATA)>
            <!ELEMENT word_conf_21_30 (#CDATA)>
            <!ELEMENT word_conf_31_40 (#CDATA)>
            <!ELEMENT word_conf_41_50 (#CDATA)>
            <!ELEMENT word_conf_51_60 (#CDATA)>
            <!ELEMENT word_conf_61_70 (#CDATA)>
            <!ELEMENT word_conf_71_80 (#CDATA)>
            <!ELEMENT word_conf_81_90 (#CDATA)>
            <!ELEMENT word_conf_91_100 (#CDATA)>
            <!ELEMENT album (#CDATA)>
            <!ELEMENT artist (#CDATA)>
            <!ELEMENT bitrate (#CDATA)>
            <!ELEMENT creator (#CDATA)>
            <!ELEMENT height (#CDATA)>
            <!ELEMENT length (#CDATA)>
            <!ELEMENT preview-image (#CDATA)>
            <!ELEMENT rotation (#CDATA)>
            <!ELEMENT title (#CDATA)>
            <!ELEMENT track (#CDATA)>
            <!ELEMENT width? (#CDATA)>
    ]>
