
## Problem: khi pull request cho 1 branch: feature_newFeautre_p1 sang nhánh dev nhưng bị lỗi merge conflict
## Cause: nhánh dev và nhánh feature_newFeautre_p1 đã cùng modify chung 1 file và 1 vị trí dẫn đến lỗi conflict trên

#### 1.Trên Visual studio, checkout nhánh origin/dev, nếu nhánh dev ở local có history khác origin dev thì xóa nhánh dev ở local đi, checkout lại origin/dev mới, đảm bảo rằng history trên local giống với trên remote

##### History nhánh dev ở local
![image](https://github.com/TrdHuy/ArtWiz/assets/32306489/b8519abc-519c-403a-a4d7-3f6c97b3eb83)

##### History nhánh dev ở remote
![image](https://github.com/TrdHuy/ArtWiz/assets/32306489/7df4178c-bcac-484c-8cce-3262aad7fcc6)

đảm bảo rằng history local và remote luôn đồng nhất để tránh lỗi merge conflict

#### 2.Tại nhánh feature_newFeautre_p1, chọn Merge into Current Branch
![image](https://github.com/TrdHuy/ArtWiz/assets/32306489/239a5cd2-a98d-44db-95fa-d8096da4951b)

#### 3.Resolve conflict trên Visual studio
