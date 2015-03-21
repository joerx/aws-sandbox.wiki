```
[jhenning@vostros aws (master)]$ node s3upload.js 

uploading:
- 16384 / 50785
- 32768 / 50785
- 49152 / 50785
- 50785 / 50785

upload complete:
{ ETag: '"91d5c4c381bc40cb3aae7ae0016900b9"',
  Location: 'https://test-joerx.s3.amazonaws.com/i7im8aj8' }

did upload:
{ key: 'i7im8aj8',
  location: 'https://test-joerx.s3.amazonaws.com/i7im8aj8',
  etag: '"91d5c4c381bc40cb3aae7ae0016900b9"' }

object info:
{ AcceptRanges: 'bytes',
  LastModified: 'Sat, 21 Mar 2015 06:09:22 GMT',
  ContentLength: '50785',
  ETag: '"91d5c4c381bc40cb3aae7ae0016900b9"',
  ContentType: 'image/jpg',
  Metadata: {} }

unknown object:
[Error: No object with key foo]
```