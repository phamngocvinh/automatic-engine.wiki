<!-- PROJECT LOGO -->
<br />
<p align="center">

 <a href="https://github.com/phamngocvinh/automatic-engine">
    <img src="https://github.com/phamngocvinh/automatic-engine/blob/main/images/icon-192x192.png" alt="Logo" width="80" height="80">
  </a>

  <h3 align="center">Usage Example</h3>

  <p align="center">
    Advanced options demo
    <br />
    <a href="https://github.com/phamngocvinh/automatic-engine"><strong>Explore the docs »</strong></a>
    <br />
    <br />
    <a href="https://github.com/phamngocvinh/automatic-engine/wiki/Usage-Example">View Demo</a>
    ·
    <a href="https://github.com/phamngocvinh/automatic-engine/issues">Report Bug</a>
    ·
    <a href="https://github.com/phamngocvinh/automatic-engine/issues">Request Feature</a>
  </p>
</p>

<!-- TABLE OF CONTENTS -->
<details open="open">
  <summary><h2 style="display: inline-block">Table of Contents</h2></summary>
  <ol>
    <li>
      <a href="#insert-into">Insert Into</a>
    </li>
    <li>
      <a href="#numbering">Numbering</a>
    </li>
    <li>
      <a href="#date">Date</a>
    </li>
    <li>
      <a href="#regex">Regex</a>
    </li>
  </ol>
</details>

<!-- Insert Into -->
# Insert Into

Allow you to insert word to file name

0. Test data:
> dummy_no1.txt
> 
> dummy_no2.txt
> 
> dummy_no3.txt

1. Insert word you want to insert to file name
2. Insert location you want to insert into
> Into location is [Zero-based](https://en.wikipedia.org/wiki/Zero-based_numbering) number

![Insert Demo](https://github.com/phamngocvinh/automatic-engine/blob/main/images/demo_insert1.jpg "Insert")

## Execution Result:
> dummy_document_no1.txt
> 
> dummy_document_no2.txt
> 
> dummy_document_no3.txt

3. `Last` option

You can also use `Last` checkbox option to insert word to the end of file name

![Insert Demo](https://github.com/phamngocvinh/automatic-engine/blob/main/images/demo_insert2.jpg "Insert")

Execution Result:
> dummy_no1_document.txt
> 
> dummy_no2_document.txt
> 
> dummy_no3_document.txt


<!-- Numbering -->
# Numbering

Allow you to place Ascending or Descending number into file name

0. Test data:
> city_document.txt
> 
> company_document.txt
> 
> corporation_document.txt

1. Insert location you want to insert into
> Into location is [Zero-based](https://en.wikipedia.org/wiki/Zero-based_numbering) number
2. Insert begin number to Increase or Decrease

![Numbering Demo](https://github.com/phamngocvinh/automatic-engine/blob/main/images/demo_numbering1.jpg "Numbering")

Execution Result:
> 1city_document.txt
> 
> 2company_document.txt
> 
> 3corporation_document.txt

3. `Format` Option

If the `Format?` option is selected. If numbering is 2 digits, the 1 digit number will add 0 to the beginning. 3 digits number will add 2 zeroes and so on.

![Numbering Demo](https://github.com/phamngocvinh/automatic-engine/blob/main/images/demo_numbering2.jpg "Numbering")

Execution Result:
> 08city_document.txt
> 
> 09company_document.txt
> 
> 10corporation_document.txt
> 
> 11corporation_document.txt

4. `Sort by` option

If `Sort by` option is selected. Files execution order will be sorted before executed.


<!-- Date -->
# Date

Allow you to add variable format Date to file name

![Date Demo](https://github.com/phamngocvinh/automatic-engine/blob/main/images/demo_date1.jpg "Date")

Execution Result:
> 2021-09-21city_document.txt
> 
> 2021-09-21company_document.txt
> 
> 2021-09-21corporation_document.txt

<!-- Regex-->
# Regex

Allow you to use `Regular Expression` to Search and Replace file name

0. Test data:
> city_document_inner.txt
> 
> company_document_outside.txt
> 
> corporation_document_top.txt

1. Input Regex and Replace

![Regex Demo](https://github.com/phamngocvinh/automatic-engine/blob/main/images/demo_regex1.jpg "Regex")

Execution Result:
> city_secret_inner.txt
> 
> company_secret_outside.txt
> 
> corporation_secret_top.txt