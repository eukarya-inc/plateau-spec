# 4.15.3.1.7 uro:TelecommunicationsCable

4.15.3.1.7	uro:TelecommunicationsCable**表  4-703**

| 型の定義 | 通信ケーブル。直埋ケーブルを対象とする。ユースケースの必要に応じて管路に格納されたケーブルを含めてもよい。 LOD0、LOD1及びLOD2ではケーブル又はまとまって埋設された複数のケーブルに対して一つのインスタンスを作成する。 LOD3では、ケーブルごとに一つのインスタンスを作成する。属性core:creationDateは運用上必須とする。 | ← |
| --- | --- | --- |
| 上位の型 | uro:Cable | ← |
| ステレオタイプ | «FeatureType» | ← |
| 継承する属性 | ← | ← |
| 属性名 | 属性の型及び多重度 | 定義 |
| gml:description       [gml::_Feature] | gml:StringOrRefType [0..1] | 都市オブジェクトの概要。 |
| gml:name       [gml::_Feature] | gml:CodeType [0..1] | 都市オブジェクトを識別する名称。文字列とする。 |
| gml:boundedBy       [gml::_Feature] | gml:Envelope [0..1] | 都市オブジェクトの範囲及び適用される空間参照系。 CityModelの場合のみ必須とする。 |
| core:creationDate       [core::_CityObject] | xs:date [0..1] | データが作成された日。 |
| core:terminationDate       [core::_CityObject] | xs:date [0..1] | データが削除された日。 |
| core:relativeToTerrain       [core::_CityObject] | core:RelativeToTerrainType [0..1] | 地表面との相対的な位置関係。標準製品仕様書では使用しない。 |
| core:relativeToWater       [core::_CityObject] | core:RelativeToWaterType [0..1] | 水面との相対的な位置関係。標準製品仕様書では使用しない。 |
| frn:class       [frn::CityFurniture] | gml:CodeType [0..1] | 都市設備の区分。コードリスト（CityFurniture_class.xml）より選択する。道路付属物は、1000とする。通信設備（例：電話ボックス、電柱）は1010とする。保安設備（例：門、フェンス）は1020とする。その他の施設は1030とする。 |
| frn:function       [frn::CityFurniture] | gml:CodeType [0..*] | 都市設備の種類。コードリスト（CityFurniture_function.xml）より選択する。なお、区画線と道路標示について、形状・寸法・色が同一、かつ、設置される場所が同一のものは、区画線とする。 |
| frn:usage       [frn::CityFurniture] | gml:CodeType [0..*] | 都市設備の主な使い道。コードリストより選択する。本属性を使用する場合は、コードリスト（CityFurniture_usage.xml）を作成する。 |
| uro:occupierType       [uro::UtilityNetworkElement] | gml:CodeType [0..1] | 事業者の種類。コードリスト（UtilityNetworkElement_occupierType.xml）より選択する。 |
| uro:occupierName       [uro::UtilityNetworkElement] | gml:CodeType [0..1] | 事業者の名称。コードリスト（UtilityNetworkElement_occupierName.xml）より選択する。 |
| uro:year       [uro::UtilityNetworkElement] | xs:gYear [0..1] | 埋設された年度。 |
| uro:yearType       [uro::UtilityNetworkElement] | gml:CodeType [0..1] | 埋設された年度の確からしさ。コードリスト（UtilityNetworkElement_yearType.xml）より選択する。 |
| uro:administrator       [uro::UtilityNetworkElement] | gml:CodeType [0..1] | 埋設物の主管事業者。コードリスト（UtilityNetworkElement_administrator.xml）より選択する。 |
| uro:routeStartNode       [uro::UtilityLink] | xs:string [0..1] | 路線又は系統の開始ノード。`[路線名]`又は`[路線]`-`[区間名]`とする。 |
| uro:startNode       [uro::UtilityLink] | xs:string [0..1] | 開始ノードとなる設備（uro:Appurtenance）又は、格納設備（uro:UtilityNodeContainerの下位クラス）の識別子。 uro:Appurtenance又はuro:UtilityNodeContainerの下位クラスuro:FacilityIdAttributeの属性idの値に一致する。 |
| uro:routeEndNode       [uro::UtilityLink] | xs:string [0..1] | 路線又は系統の開始ノード。`[路線名]`又は`[路線]`-`[区間名]`とする。 |
| uro:endNode       [uro::UtilityLink] | xs:string [0..1] | 終了ノードとなる設備（uro:Appurtenance）又は、格納設備（uro:UtilityNodeContainerの下位クラス）の識別子。 uro:Appurtenance又はuro:UtilityNodeContainerの下位クラスuro:FacilityIdAttributeの属性idの値に一致する。 |
| uro:depth       [uro::UtilityLink] | gml:LengthType [0..1] | 土被りの深さ。単位はm。 |
| uro:minDepth       [uro::UtilityLink] | gml:LengthType [0..1] | 土被りの深さが幅をもつ場合の最小深さ。単位はm。 |
| uro:maxDepth       [uro::UtilityLink] | gml:LengthType [0..1] | 土被りの深さが幅をもつ場合の最大深さ。単位はm。 |
| uro:maxWidth       [uro::UtilityLink] | gml:LengthType [0..1] | 埋設物が存在する最大幅。単位はｍ。 |
| uro:offset       [uro::UtilityLink] | gml:LengthType [0..1] | オフセット量。単位はm。 |
| uro:material       [uro::UtilityLink] | gml:CodeType [0..1] | 材質の種類。コードリスト（UtilityNetworkElement_material.xml）より選択する。 |
| uro:columns       [uro::Cable] | xs:integer [0..1] | 段数。 |
| uro:rows       [uro::Cable] | xs:integer [0..1] | 条数。 |
| uro:cables       [uro::Cable] | xs:integer [0..1] | 列数。 |
| 継承する関連役割 | ← | ← |
| 関連役割名 | 関連役割の型及び多重度 | 定義 |
| core:externalReference             [core::_CityObject] | core:ExternalReference [0..*] | 外部への参照。標準製品仕様書では使用しない。 |
| gen:dateAttribute             [core::_CityObject] | gen:dateAttribute [0..*] | 日付型属性。属性を追加したい場合に使用する。 |
| gen:doubleAttribute             [core::_CityObject] | gen:doubleAttribute [0..*] | 実数型属性。属性を追加したい場合に使用する。 |
| gen:genericAttributeSet             [core::_CityObject] | gen:genericAttributeSet [0..*] | 汎用属性のセット。属性を追加したい場合に使用する。 |
| gen:intAttribute             [core::_CityObject] | gen:intAttribute [0..*] | 整数型属性。属性を追加したい場合に使用する。 |
| gen:measureAttribute             [core::_CityObject] | gen:measureAttribute [0..*] | 単位付き数値型属性。属性を追加したい場合に使用する。 |
| gen:stringAttribute             [core::_CityObject] | gen:stringAttribute [0..*] | 文字列型属性。属性を追加したい場合に使用する。 |
| gen:uriAttribute             [core::_CityObject] | gen:uriAttribute [0..*] | URI型属性。属性を追加したい場合に使用する。 |
| uro:pointCloud             [core::_CityObject] | uro:AbstractPointCloud [0..1] | ポイントクラウドへの参照。 |
| frn:lod1Geometry             [frn::CityFurniture] | gml:_Geometry [0..1] | LOD1の幾何形状。形状をそれが占有している範囲（面）に一律の高さを与えて押し出した立体（gml:Solid）として表現する。ただし、他の地物の面と一体として表現されるべきものは面（gml:MultiSurface）として表現する。詳細は各モデルのLOD定義を参照すること。 |
| frn:lod1ImplicitRepresentation             [frn::CityFurniture] | core:ImplicitGeometry [0..1] | 繰り返しオブジェクト（LOD1）への参照。標準製品仕様書では埋設物モデルのみ使用することを可とする。 |
| frn:lod2Geometry             [frn::CityFurniture] | gml:_Geometry [0..1] | LOD2の幾何形状。その主要な部分の外形を面の集まり又は立体として表現する。詳細は各モデルのLOD定義を参照すること。 |
| frn:lod2ImplicitRepresentation             [frn::CityFurniture] | core:ImplicitGeometry [0..1] | 繰り返しオブジェクト（LOD2）への参照。標準製品仕様書では埋設物モデルのみ使用することを可とする。 |
| frn:lod3Geometry             [frn::CityFurniture] | gml:_Geometry [0..1] | LOD3の幾何形状。外形を面の集まり又は立体として表現する。詳細は各モデルのLOD定義を参照すること。 |
| frn:lod3ImplicitRepresentation             [frn::CityFurniture] | core:ImplicitGeometry [0..1] | 繰り返しオブジェクト（LOD3）への参照。標準製品仕様書では埋設物モデルのみ使用することを可とする。 |
| frn:lod4Geometry             [frn::CityFurniture] | gml:_Geometry [0..1] | LOD4の幾何形状。外形に加え、内部を表現する。詳細は各モデルのLOD定義を参照すること。標準製品仕様書では地下埋設物の場合にのみ使用する。 |
| frn:lod4ImplicitRepresentation             [frn::CityFurniture] | core:ImplicitGeometry [0..1] | 繰り返しオブジェクト（LOD4）への参照。標準製品仕様書では埋設物モデルのみ使用することを可とする。 |
| uro:cityFurnitureDetailAttribute             [frn::CityFurniture] | uro:CityFurnitureDetailAttribute [0..*] | 都市設備の詳細な内容。一つの道路標識柱に複数の道路標識が存在する場合のように、複合的な設備の場合は、設備ごとに記述する。 |
| uro:frnDataQualityAttribute             [frn::CityFurniture] | uro:DataQualityAttribute [1..1] | 作成するデータの品質に関する情報。必須とする。 |
| uro:frnDmAttribute             [frn::CityFurniture] | uro:DmAttribute [0..*] | 公共測量標準図式による図形表現に必要な情報。 |
| uro:frnFacilityAttribute             [frn::CityFurniture] | uro:FacilityAttribute [0..*] | uro:frnFacilityTypeAttribute.classによって指定された分野における施設管理情報。 |
| uro:frnFacilityIdAttribute             [frn::CityFurniture] | uro:FacilityIdAttribute [0..1] | uro:frnFacilityTypeAttribute.classによって指定された分野における施設の識別情報。 |
| uro:frnFacilityTypeAttribute             [frn::CityFurniture] | uro:FacilityTypeAttribute [0..*] | 特定分野における施設の分類情報。 |
| uro:frnKeyValuePairAttribute             [frn::CityFurniture] | uro:KeyValuePairAttribute [0..*] | コード型の属性を拡張するための仕組み。コ－ド値以外の属性を拡張する場合は、gen:_GenericAttributeの下位型を使用する。 |
| uro:offsetDepth             [uro::UtilityNetworkElement] | uro:OffsetDepth [0..*] | このリンク上に存在するオフセットデプス情報。 |
| uro:thematicShape             [uro::UtilityNetworkElement] | uro:ThematicShape [0..*] | このリンクの主題的な形状情報。高さをもった埋設物の中心線の情報。 |
| uro:lengthAttribute             [uro::UtilityLink] | uro:LengthAttribute [0..*] | このリンクの実長、亘長の情報。 |

