
## Problem: khi pull request cho 1 branch: feature_newFeautre_p1 sang nhánh dev nhưng bị lỗi merge conflict
## Cause: nhánh dev và nhánh feature_newFeautre_p1 đã cùng modify chung 1 file và 1 vị trí dẫn đến lỗi conflict trên

#### Trên Visual studio, checkout nhánh origin/dev, nếu nhánh dev ở local có history khác origin dev thì xóa nhánh dev ở local đi, checkout lại origin/dev mới
#### Tại nhánh feature_newFeautre_p1, chọn Merge into Current Branch
![image](https://github.com/TrdHuy/ArtWiz/assets/32306489/239a5cd2-a98d-44db-95fa-d8096da4951b)

#### Resolve conflict trên Visual studio
