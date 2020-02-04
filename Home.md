Welcome to the com.castsoftware.uc.lombok.documentation wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RNs)

<a name="introduction"></a>
# Introduction 
This extension provides documentation on how Project Lombok interacts with AIP JEE analysis and potential damage in analysis results.


<a name="situation"></a>
# In what situation should you install this extension?    
* When your JEE application uses Project Lombok' annotations, and you want to understand the consequences in results.     
This extension is **pure documentation**, thus it does not "install" on a triplet.       

How can one notice such a configuration is required ?     
* When the Java application's survey lists `Project Lombok` in libraries used.    
* When the Maven project file lists `lombok`as dependency.    
* When some message are listed in JEE Analyzer log.
See detailled information inside the PDF in documentation folder.
  

<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with **all AIP versions from 8.3.3** and above.    
More precise information inside the PDF.    

<a name="SupportedDBMS"></a>
# Supported DBMS servers

not applicable     


<a name="Configuration"></a>
# Configuration instructions

not applicable     

<a name="Operation"></a>
# Operation instructions

Drill down to folder **documentation**, and open the PDF.    
This is the sole content of this extension, and it is for reading.            

<a name="preparation"></a>
## Source preparation and analysis configuration instructions

not applicable     

<a name="Analysis"></a>
## Analysis processing

not applicable     


<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
**JEE analyzer log**     

**TODO AGR: replace with JEE analyzer messages due to Lombok annotations (log variable not resolved,...)**    
    
...    

<a name="expect"></a>
# What results can you expect?

not applicable     


<a name="rules"></a>
## List of quality rules

none


<a name="KnownIssues"></a>
# Known issues

- holistic knowledge of Lombok presence is a work in progress.     

<a name="Limitations"></a>
# Limitations and potential enhancements

- provide full Delombok automation    : see future specific extension.    
- provide statistics on Lombok annotation usage, with estimation on impact of not delombking for AIP analysis results     

<a name="RNs"></a>
## Release Notes

## Version 1.0.0 Release Notes
* Initial publication

## Version 1.1.0 Release Notes
* Chapter reorganization     
* More details on the Delombok option    

## Version 1.2.0 Release Notes
* Updates, including with JEE Analyzer versions (in 1.0.x and 1.2.x branches) fixing the first annotations    
* Addition of a new page : Lombok annotations - the list versus the QRs    

## Version 1.3.0 Release Notes
* Update of page : Lombok annotations - the list versus the QRs : new consequence for @Getter usage    

## Version 1.4.0 Release Notes
* Update of page :  Project Lombok mecanisms, damage for AIP ...and support : misc updates and QRs references.    
* Update of page : Lombok annotations - the list versus the QRs : + @UtilityClass experimental annotation.   
