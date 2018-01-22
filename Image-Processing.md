Communication between devices using the [DICOM network protocol](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC61235/) is done via [TCP](https://en.wikipedia.org/wiki/Transmission_Control_Protocol) and [IP](https://en.wikipedia.org/wiki/IP_address). To establish a connection, devices or applications negotiate who is the client and who is the server and establish an association. Once associated, orders can be sent to copy, save, delete and move [DICOM objects](http://isdis.net/wp-content/uploads/2015/12/caffery_objects_IM.pdf). [DICOM objects](http://isdis.net/wp-content/uploads/2015/12/caffery_objects_IM.pdf) are not limited to image data, it contains a data structure with a large amount of meta information. Each element within a [DICOM object](http://isdis.net/wp-content/uploads/2015/12/caffery_objects_IM.pdf) is classified according to a dictionary of identifying tags uniquely a data field. Among these labels, very numerous, there are fields that point to the patient's data (name, date of birth), data of the image and to what study and series the object belongs. To clarify what a series in [DICOM](http://isdis.net/wp-content/uploads/2015/12/caffery_objects_IM.pdf) is, we must refer to the hierarchy, present in the following diagram. In this standard one patient has multiple studies, one study has multiple series and a series has multiple instances (images, [DICOM objects](http://isdis.net/wp-content/uploads/2015/12/caffery_objects_IM.pdf)).

<img src="https://github.com/MIMBCD-UI/master-dissertation/blob/master/src/images/dicom_objects.png"/>

## Example ([DICOM Server](https://github.com/MIMBCD-UI/prototype-cornerstone/blob/master/README.md#run))

[Image](https://drive.google.com/file/d/1Htm3NJB8H6XIOXqfgI5YUsYXfe2amiT7/view?usp=sharing)

<img src="https://github.com/MIMBCD-UI/prototype-cornerstone/blob/master/assets/orthanc_example.svg"/>

[Orthanc Server](http://localhost:8042/)

[Patients](http://localhost:8042/patients/)

[Studies](http://localhost:8042/studies/)

[Series](http://localhost:8042/series/)

[Instances](http://localhost:8042/instances/)

`numImages` => `counter(imageId)`

### Source Code JSON Files

#### Study List

[`studyList.json`](https://github.com/MIMBCD-UI/prototype-cornerstone/blob/master/src/studyList.json)

```
{
    "studyList": [
        {
            "patientName" : "Anonymized1",
            "patientId" : "5A7A314A-B881-4BEF-91AA-73258CA96675",
            "studyDate" : "20160216",
            "modality" : "US",
            "studyDescription" :"Breast",
            "numImages" : 1,
            "studyId" : "usbreaststudy"
        },
        {
            "patientName" : "Anonymized2",
            "patientId" : "9AF6DD70-51D7-457E-AF53-30CCDC5D7126",
            "studyDate" : "20131101",
            "modality" : "US",
            "studyDescription" :"Breast",
            "numImages" : 6,
            "studyId" : "usmgbreaststudy"
        },
        {
            "patientName" : "Anonymized3",
            "patientId" : "1E60E211-42B6-4556-A1F6-223E85AD38A6",
            "studyDate" : "20161205",
            "modality" : "US",
            "studyDescription" :"Breast",
            "numImages" : 1,
            "studyId" : "us2breaststudy"
        }
    ]
}
```

#### Studies

[`anonymized5.json`](https://github.com/MIMBCD-UI/prototype-cornerstone/blob/master/src/studies/anonymized5.json)

```
{
    "patientName" : "Anonymized5",
    "patientId" : "ef05fc61-700f-4f2c-a00e-48cea2443063",
    "studyDate" : "20160210",
    "modality" : "US^MG",
    "studyDescription" :"Breast^Mamografia",
    "numImages" : 10,
    "studyId" : "anonymized5",
    "seriesList" : [
        {
            "seriesDescription": "US",
            "seriesNumber" : "2",
            "instanceList" : [
                {"imageId" : "1.3.51.0.7.4246911301.9636.17487.37142.15423.63151.40726"},
                {"imageId" : "1.3.51.0.7.4246911301.9636.17487.37142.15423.63151.94949"}
            ]
        }
    ]
}
```