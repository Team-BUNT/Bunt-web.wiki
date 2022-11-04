# Firebase

- 파이어베이스는 nosql 이다.
- 기본적으로 파이어베이스는 컬렉션(Collection) | 문서(Document) | 필드(Field) 형태를 나타내고 있다.

## FireStore

> _예시는 여기에서 확인할 수 있습니다 => [example](https://github.com/firebase/snippets-web/tree/36740fb2c39383621c0c0a948236e9eab8a71516/snippets/firestore-next/test-firestore)_

### ReadData
```javascript
import { doc, getDoc } from "firebase/firestore";

/** 해당하는 필드값 바로 가져오기
* doc(db, collectionID, documentID) 
*/
const docRef = doc(db, "cities", "SF"); 
const docSnap = await getDoc(docRef);

if (docSnap.exists()) {
  console.log("Document data:", docSnap.data());
} else {
  // doc.data()가 없는 상황 ( 데이터가 없는 상황 ) 
  console.log("No such document!");
}


import { collection, getDocs } from "firebase/firestore"; 

/** 해당하는 문서들 모두 가져오기 
* getDocs(collection(db, collectionID)) 
*/
const querySnapshot = await getDocs(collection(db, "users"));
querySnapshot.forEach((doc) => {
  console.log(`${doc.id} => ${doc.data()}`);
});

import { query, where } from "firebase/firestore";

/** 필터
* query(collection(db, documentId), condition)
*/
const q = query(citiesRef, where('country', 'in', ['USA', 'Japan']));
const q = query(citiesRef, where("population", ">", 100000), orderBy("population"));
const q1 = query(citiesRef, where("state", ">=", "CA"), where("state", "<=", "IN"));
const q2 = query(citiesRef, where("state", "==", "CA"), where("population", ">", 1000000));
const q = query(citiesRef, where("population", ">", 100000), orderBy("population"), limit(2));

const museums = query(collectionGroup(db, 'landmarks'), where('type', '==', 'museum'));
const querySnapshot = await getDocs(museums);
querySnapshot.forEach((doc) => {
    console.log(doc.id, ' => ', doc.data());
});

```

## FireStorage

### Reference

- 해당 storage 값에 대한 계층 구조를 확인할 수 있습니다.
```javascript
import { getStorage, ref } from "firebase/storage";

const storage = getStorage();

// Points to the root reference
const storageRef = ref(storage);

// Points to 'images'
const imagesRef = ref(storageRef, 'images');

// Points to 'images/space.jpg'
// Note that you can use variables to create child values
const fileName = 'space.jpg';
const spaceRef = ref(imagesRef, fileName);

// File path is 'images/space.jpg'
const path = spaceRef.fullPath;

// File name is 'space.jpg'
const name = spaceRef.name;

// Points to 'images'
const imagesRefAgain = spaceRef.parent;
```