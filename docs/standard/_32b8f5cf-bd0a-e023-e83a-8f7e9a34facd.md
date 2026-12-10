# 7.2.4.1 フォルダ構成

7.2.4.1	フォルダ構成データ製品のフォルダ構成を示す。

**表  7-9 — フォルダ構成**

| フォルダ構成 | ← | ← | ← | ← | ← | フォルダ名 | フォルダの説明 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ![Image](images/_32b8f5cf-bd0a-e023-e83a-8f7e9a34facd_img001.png) | ← |  | ← | ← | ← | `[都市コード]_[都市名英名]_[提供者区分]_[整備年度]_citygml_[更新回数]_[オプション]` | 成果品を格納するフォルダのルート。このフォルダの直下に格納するファイルは索引図及びREADMEのみであり、その他のファイルはこのフォルダに設けたサブフォルダに格納する。フォルダの名称は、ルートフォルダの命名規則に従う。 |
|  | ← | ![Image](images/_32b8f5cf-bd0a-e023-e83a-8f7e9a34facd_img002.png) | ← |  | ← | codelists | ルートフォルダ直下に作成された、コードリストを格納するフォルダ。3D都市モデルが参照する全てのコードリストを格納する。 |
|  | ← | ![Image](images/_32b8f5cf-bd0a-e023-e83a-8f7e9a34facd_img003.png) | ← |  | ← | metadata | ルートフォルダ直下に作成された、メタデータを格納するフォルダ。 |
|  | ← | ![Image](images/_32b8f5cf-bd0a-e023-e83a-8f7e9a34facd_img004.png) | ← |  | ← | schemas | 3D都市モデルのGMLSchemaを格納するフォルダ。GMLSchemaは指定された版のi-URをG空間情報センターより入手する。以下に示す構造でサブフォルダを設け、GMLSchemaファイルを格納する。 /iur/uro/3.2/urbanObject.xsd /iur/urf/3.2/urbanFunction.xsd |
|  | ← | ![Image](images/_32b8f5cf-bd0a-e023-e83a-8f7e9a34facd_img005.png) | ← |  | ← | specification | ルートフォルダ直下に作成された、拡張製品仕様書（PDF形式、Excel形式）を格納するフォルダ。 |
|  | ← | ![Image](images/_32b8f5cf-bd0a-e023-e83a-8f7e9a34facd_img006.png) | ← |  | ← | udx | ルートフォルダ直下に作成された、3D都市モデルを格納するフォルダ。このフォルダの直下に、接頭辞ごとのサブフォルダ（例：bldg）を作成し、そのサブフォルダの中に指定されたファイル単位で区切られた全ての3D都市モデルのファイルを格納する。 |
|  | ← | ← | ← | ![Image](images/_32b8f5cf-bd0a-e023-e83a-8f7e9a34facd_img007.png) | ← | area | 区域モデルを格納するフォルダ。拡張製品仕様書に追加した地物のうち、urf:Zoneを継承する地物を含む。（urf:UnclassifiedBlankarea（非線引き用途白地）、urf:UnclassifiedUseDistrict（非線引き用途地域））を含む。 |
|  | ← | ← | ← | ![Image](images/_32b8f5cf-bd0a-e023-e83a-8f7e9a34facd_img008.png) | ← | bldg | 建築物モデルを格納するフォルダ。 |
|  | ← | ← | ← | ![Image](images/_32b8f5cf-bd0a-e023-e83a-8f7e9a34facd_img009.png) | ← | brid | 橋梁モデルを格納するフォルダ。 |
|  | ← | ← | ← | ![Image](images/_32b8f5cf-bd0a-e023-e83a-8f7e9a34facd_img010.png) | ← | cons | その他の構造物モデルを格納するフォルダ |
|  | ← | ← | ← | ![Image](images/_32b8f5cf-bd0a-e023-e83a-8f7e9a34facd_img011.png) | ← | dem | 地形モデルを格納するフォルダ。 |
|  | ← | ← | ← | ![Image](images/_32b8f5cf-bd0a-e023-e83a-8f7e9a34facd_img012.png) | ← | ext | 拡張製品仕様書で追加した地物（ただし、urf:Zoneを継承する地物は除く）を格納するフォルダ。 |
|  | ← | ← | ← | ![Image](images/_32b8f5cf-bd0a-e023-e83a-8f7e9a34facd_img013.png) | ← | fld | 災害リスク（浸水）モデルのうち、洪水浸水想定区域を格納するフォルダ。区域図ごとにサブフォルダを作成する。サブフォルダの構成及び名称は、別途示す。 |
|  | ← | ← | ← | ![Image](images/_32b8f5cf-bd0a-e023-e83a-8f7e9a34facd_img014.png) | ← | frn | 都市設備を格納するフォルダ。 |
|  | ← | ← | ← | ![Image](images/_32b8f5cf-bd0a-e023-e83a-8f7e9a34facd_img015.png) | ← | gen | 汎用都市オブジェクトを格納するフォルダ。 |
|  | ← | ← | ← | ![Image](images/_32b8f5cf-bd0a-e023-e83a-8f7e9a34facd_img016.png) | ← | htd | 災害リスク（浸水）モデルのうち、高潮浸水想定区域を格納するフォルダ。区域図ごとにサブフォルダを作成する。サブフォルダの構成及び名称は、別途示す。 |
|  | ← | ← | ← | ![Image](images/_32b8f5cf-bd0a-e023-e83a-8f7e9a34facd_img017.png) | ← | ifld | 災害リスク（浸水）モデルのうち、内水浸水想定区域を格納するフォルダ。区域図ごとにサブフォルダを作成する。サブフォルダの構成及び名称は、別途示す。 |
|  | ← | ← | ← | ![Image](images/_32b8f5cf-bd0a-e023-e83a-8f7e9a34facd_img018.png) | ← | lsld | 災害リスク（土砂災害）モデルを格納するフォルダ。 |
|  | ← | ← | ← | ![Image](images/_32b8f5cf-bd0a-e023-e83a-8f7e9a34facd_img019.png) | ← | luse | 土地利用モデルを格納するフォルダ。 |
|  | ← | ← | ← | ![Image](images/_32b8f5cf-bd0a-e023-e83a-8f7e9a34facd_img020.png) | ← | rfld | 災害リスク（浸水）モデルのうち、ため池ハザードマップを格納するフォルダ。ハザードマップごとにサブフォルダを作成する。サブフォルダの構成及び名称は、別途示す。 |
|  | ← | ← | ← | ![Image](images/_32b8f5cf-bd0a-e023-e83a-8f7e9a34facd_img021.png) | ← | rwy | 交通（鉄道）モデルを格納するフォルダ。 |
|  | ← | ← | ← | ![Image](images/_32b8f5cf-bd0a-e023-e83a-8f7e9a34facd_img022.png) | ← | squr | 交通（広場）モデルを格納するフォルダ。 |
|  | ← | ← | ← | ![Image](images/_32b8f5cf-bd0a-e023-e83a-8f7e9a34facd_img023.png) | ← | tnm | 災害リスク（浸水）モデルのうち、津波浸水想定を格納するフォルダ。津波浸水想定ごとにサブフォルダを作成する。サブフォルダの構成及び名称は、別途示す。 |
|  | ← | ← | ← | ![Image](images/_32b8f5cf-bd0a-e023-e83a-8f7e9a34facd_img024.png) | ← | tran | 道路モデルのデータを格納するフォルダ。 |
|  | ← | ← | ← | ![Image](images/_32b8f5cf-bd0a-e023-e83a-8f7e9a34facd_img025.png) | ← | trk | 交通（徒歩道）モデルを格納するフォルダ。 |
|  | ← | ← | ← | ![Image](images/_32b8f5cf-bd0a-e023-e83a-8f7e9a34facd_img026.png) | ← | tun | トンネルモデルを格納するフォルダ。 |
|  | ← | ← | ← | ![Image](images/_32b8f5cf-bd0a-e023-e83a-8f7e9a34facd_img027.png) | ← | ubld | 地下街モデルを格納するフォルダ。 |
|  | ← | ← | ← | ![Image](images/_32b8f5cf-bd0a-e023-e83a-8f7e9a34facd_img028.png) | ← | urf | 都市計画決定情報モデルを格納するフォルダ。 |
|  | ← | ← | ← | ![Image](images/_32b8f5cf-bd0a-e023-e83a-8f7e9a34facd_img029.png) | ← | unf | 地下埋設物モデルの格納するフォルダ。 |
|  | ← | ← | ← | ![Image](images/_32b8f5cf-bd0a-e023-e83a-8f7e9a34facd_img030.png) | ← | veg | 植生モデルを格納するフォルダ。 |
|  | ← | ← | ← | ![Image](images/_32b8f5cf-bd0a-e023-e83a-8f7e9a34facd_img031.png) | ← | wtr | 水部モデルを格納するフォルダ。 |
|  | ← | ← | ← | ![Image](images/_32b8f5cf-bd0a-e023-e83a-8f7e9a34facd_img032.png) | ← | wwy | 交通（航路）モデルを格納するフォルダ |

