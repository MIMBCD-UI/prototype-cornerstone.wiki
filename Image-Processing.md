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