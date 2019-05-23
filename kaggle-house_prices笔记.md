一、解决kaggle问题的一般步骤：
	1）识别问题
	2）探索数据
	3）数据预处理（数据清洗-Data Cleaning）
	4）将train.csv分成train和valid数据
	5）构造新的重要特征数据
	6）应用算法模型
	7）优化模型
	8）选择提取重要特征
	9）再次选择模型，进行优化
	10）调参
	11）重复上述过程，进一步调优
	12）预测
	
	如何简化步骤的话：
	1）探索数据
	2）特征工程
	3）建立模型
	4）调参
	5）预测提交
	
	数据科学家大部分把60%左右的时间都花在数据清洗和应用模型算法上面。
	
二、工具
	Anaconda,包含大部分数据科学所需要的包；
	常用的包：
	pandas:将数据转化成dataframe形式进行操作，一般和numpy包一起配合使用；
	scikit-learn:机器学习算法模型；
	matplotlib:用来画图；
	以及xgboost,keras,tqdm等
	
	扩展：
	(1)DataFrame是python中Pandas库中的一种数据结构，它类似excel，是一种二维表;
		也有点像maatlab中的矩阵，但matlab矩阵只能放数值型值，而DataFrame的单元格可以存放数值和字符串等。
		
		示例：df1 = pd.DataFrame(np.random.randn(4,4), index=['1','2','3','4'], columns=list('ABCD'))
		参数介绍：第一个参数是存放在DataFrame中的数据；
				  第二个参数index是行名；
				  第三个参数columns是列名。
	
三、针对house_prices项目实战分析
	3.1 识别问题
		首先确定问题是分类还是回归。通过问题和数据就可以判断出来。
		数据由X和label列构成，label列可以是一列也可以是多列，可以是二进制也可以是实数，如果是二进制时，问题属于分类；如果是实数，则问题属于回归。
	
		根据给出的训练集中房屋的特征变量进行建模，来预测一个房屋的房价。
		对给定的测试集的每一个房屋预测房价，结果为具体的价格数值.
		衡量标准是：房屋售价。
		
		练习技能：创造性的特征工程(creative feature engineering)和先进的回归技术(RF和gradient boosting)
		
	3.2 探索数据
		(1)训练数据集中房屋特征有79个：
                赛题给我们79个描述房屋的特征，要求我们据此预测房屋的最终售价，即对于测试集中每个房屋的ID给出对于的SalePrice字段的预测值，主要考察我们数据清洗、特征工程、模型搭建及调优等方面的技巧。本赛题是典型的回归类问题，评估指标选用的是均方根误差（RMSE），为了使得价格的高低对结果的评估有均等的影响，赛题均方根误差基于预测值和实际值分别取对数对数来计算。
               特征初步分析：
  SalePrice： 房屋售价，我们要预测的label，类型：数值型，单位：美元
  MSSubClass:The building class， 建筑的等级，类型：类别型
  MSZoning: The general zoning classification，区域分类，类型：类别型
  LotFrontage:Linear feet of street connected to property， 距离街道的直线距离，类型：数值型，单位：英尺
  LotArea: Lot size in square feet，地皮面积，类型：数值型，单位：平方英尺
  Street: Type of road access，街道类型，类型：类别型
  Alley: Type of alley access，巷子类型，类型：类别型
  LotShape:General shape of property， 房子整体形状，类型：类别型
  LandContour: Flatness of the property，平整度级别，类型：类别型
  Utilities: Type of utilities available，公共设施类型，类型：类别型
 LotConfig:Lot configuration, 房屋配置，类型：类别型
  LandSlope: Slope of property, 倾斜度，类型：类别型
  Neighborhood:Physical locations within Ames city limits, 市区物理位置，类型：类别型
  Condition1:Proximity to main road or railroad, 主干道或者铁路便利程度，类型：类别型
  Condition2:Proximity to main road or railroad (if a second is present) 主干道或者铁路便利程度，类型：类别型
  BldgType:Type of dwelling, 住宅类型，类型：类别型
  HouseStyle:Style of dwelling, 住宅风格，类型：类别型
  OverallQual:Overall material and finish quality, 整体材料和饰面质量，类型：数值型
  OverallCond:Overall condition rating, 总体状况评价，类型：数值型
  YearBuilt:Original construction date, 建筑年份，类型：数值型
  YearRemodAdd:Remodel date, 改建年份，类型：数值型
  RoofStyle:Type of roof, 屋顶类型，类型：类别型
  RoofMatl:Roof material, 屋顶材料，类型：类别型
  Exterior1st:Exterior covering on house, 住宅外墙，类型：类别型
  Exterior2nd:Exterior covering on house (if more than one material), 住宅外墙，类型：类别型
  MasVnrType:Masonry veneer type, 砌体饰面类型，类型：类别型
  MasVnrArea:Masonry veneer area in square feet, 砌体饰面面积，类型：数值型，单位：平方英尺
  ExterQual:Exterior material quality, 外部材料质量，类型：类别型
  ExterCond:Present condition of the material on the exterior, 外部材料的现状，类型：类别型
  Foundation:Type of foundation, 地基类型，类型：类别型
  BsmtQual:Height of the basement, 地下室高度，类型：类别型
  BsmtCond:General condition of the basement, 地下室概况，类型：类别型
  BsmtExposure:Walkout or garden level basement walls, 花园地下室墙，类型：类别型
  BsmtFinType1:Quality of basement finished area, 地下室装饰质量，类型：类别型
  BsmtFinSF1:Type 1 finished square feet, 地下室装饰面积，类型：类别型
  BsmtFinType2:Quality of second finished area (if present), 地下室装饰质量，类型：类别型
  BsmtFinSF2:Type 2 finished square feet, 地下室装饰面积，类型：类别型
  BsmtUnfSF:Unfinished square feet of basement area, 未装饰的地下室面积，类型：数值型，单位：平方英尺
  TotalBsmtSF:Total square feet of basement area, 地下室总面积，类型：数值型，单位：平方英尺
  Heating:Type of heating, 供暖类型，类型：类别型
  HeatingQC:Heating quality and condition, 供暖质量和条件，类型：类别型
  CentralAir:Central air conditioning, 中央空调状况，类型：类别型
  Electrical:Electrical system, 电力系统，类型：类别型
  1stFlrSF: First Floor square feet,首层面积，类型：数值型，单位：平方英尺
  2ndFlrSF:Second floor square feet, 二层面积，类型：数值型，单位：平方英尺
  LowQualFinSF:Low quality finished square feet (all floors), 低质装饰面积，类型：数值型，单位：平方英尺
  GrLivArea:Above grade (ground) living area square feet, 地面以上居住面积，类型：数值型，单位：平方英尺
  BsmtFullBath: Basement full bathrooms,地下室全浴室，类型：数值
  BsmtHalfBath:Basement half bathrooms, 地下室半浴室，类型：数值
  FullBath:Full bathrooms above grade, 高档全浴室，类型：数值
  HalfBath:Half baths above grade, 高档半浴室，类型：数值
  BedroomAbvGr:Number of bedrooms above basement level, 地下室以上的卧室数量，类型：数值
  KitchenAbvGr:Number of kitchens, 厨房数量，类型：数值
  KitchenQual:Kitchen quality, 厨房质量，类型：类别型
  TotRmsAbvGrd:Total rooms above grade (does not include bathrooms), 地上除卧室以外的房间数，类型：数值
  Functional: Home functionality rating, 房屋功用性评级，类型：类别型
  Fireplaces:Number of fireplaces, 壁炉数量，类型：数值
  FireplaceQu:Fireplace quality, 壁炉质量，类型：类别型
  GarageType:Garage location, 车库位置，类型：类别型
  GarageYrBlt:Year garage was built, 车库建造年份，类别：数值型
  GarageFinish:Interior finish of the garage, 车库内饰，类型：类别型
  GarageCars:Size of garage in car capacity, 车库车容量大小，类别：数值型
  GarageArea:Size of garage in square feet, 车库面积，类别：数值型，单位：平方英尺
  GarageQual:Garage quality, 车库质量，类型：类别型
  GarageCond: Garage condition, 车库条件，类型：类别型
  PavedDrive:Paved driveway, 铺的车道情况，类型：类别型
  WoodDeckSF:Wood deck area in square feet, 木地板面积，类型：数值型，单位：平方英尺
  OpenPorchSF:Open porch area in square feet, 开放式门廊区面积，类型：数值型，单位：平方英尺
  EnclosedPorch:Enclosed porch area in square feet, 封闭式门廊区面积，类型：数值型，单位：平方英尺
  3SsnPorch:Three season porch area in square feet, 三个季节门廊面积，类型：数值型，单位：平方英尺
  ScreenPorch:Screen porch area in square feet, 纱门门廊面积，类型：数值型，单位：平方英尺
  PoolArea:Pool area in square feet, 泳池面积，类型：数值型，单位：平方英尺
  PoolQC:Pool quality,泳池质量，类型：类别型
  Fence:Fence quality 围墙质量，类型：类别型
  MiscFeature:Miscellaneous feature not covered in other categories, 其他特征，类型：类别型
  MiscVal:$Value of miscellaneous feature, 其他杂项特征值，类型：类别型
  MoSold:Month Sold, 卖出月份，类别：数值型
  YrSold:Year Sold, 卖出年份，类别：数值型
  SaleType:Type of sale, 交易类型，类型：类别型
  SaleCondition:Condition of sale, 交易条件，类型：类别型

		(2)观察数据表结构
			import pandas as pd
			train = pd.read_csv('../input/train.csv')
			print(train.tail())      # 查看后5行数据
			print(train.head())      # 查看前5行数据
			print(train.describe())  # 查看DataFrame的基本统计量，数量(count)、均值(mean)、标准差(std)、最小值(min)等
			
		(3)看看各变量对分类标签的影响
			如性别的影响，通过可视化可以发现，生还的乘客中女性多于男性。
                （4）绘制特征变量与目标值Y的关系图，查看哪些是离群点，将离群点去除。
                    # 绘制图-方法一
                    # var = 'GrLivArea'
                    # data = pd.concat([train['SalePrice'], train[var]], axis=1)
                    # data.plot.scatter(x=var, y='SalePrice', ylim=(0,800000))

                    # 绘制图-方法二
                    plt.scatter(train.GrLivArea, train.SalePrice, c="blue", marker="s")
                    plt.title("Looking for outliers")
                    plt.xlabel("GrLivArea")
                    plt.ylabel("SalePrice")
                    plt.show()

              (5)使用热力图，查看哪些变量会和预测目标关系比较大，哪些变量之间会有较强的关联：针对关联性比较强的变量，可以只取其中一个特征；

	3.3 数据预处理（数据清洗-Data Cleaning）
		(1)补全特征数据/修正数据/创造数据：
		    首先查看缺失的数据,看哪个特征缺失数据最多，采用不同的处理方法： X_train.isnull().sum()
			有以下几种处理方法：
			a.针对缺失值较少的特征，可以直接用众数（数列中出现次数或频率最大的数）和
				中位数（有限数列从高到低排序后位于中间的一个或者中间两个的平均数）插补；
			b.针对缺失值较多的特征，可以考虑该特征有无数据分别对应的分类（存活率），如果分别记为S有和S无，若S有远大于S无，可以将该特征的有无数据作为特征；
			c.也可以根据其他特征变量用回归模型预测该特征的缺失值；
			
			以tatanic项目为例：
			Age:177,cabin:687,embarked:2
			age:可以取中位数插补；
			cabin：有数据的存活率远比无数据的存活率高，可以将有无cabin数据作为特征；
			embarked:可以取众数插补；
			如果fare也有缺失值，可以用均值插补；
		(2)去除对分类结果无明显影响的特征；
		(3)通过已有的特征组合出新的特征：简单分析下特征之间的关系，仅对没有特别多控制的属性有效。
		
	3.4 探索性可视化
		(1)数据特征与标签之间的关系：
			如tatanic中女人的存活率远高于男人；年龄小的（特别是小于5岁的小孩）存活率更高；客舱的等级（PClass）也与存活率有关；
		(2)数据特征之间的联系对标签的影响：
		(3)离散数据或数值型数据对标签的影响；
		
	3.5 分离数据(train_test_split)
		将训练数据集分为两部分：training data和validation data。用training data来训练模型，用validation data来校验模型。
		否则模型对训练数据可能过拟合，对训练数据拟合效果特别好，而对一个新的数据预测效果不好，致使模型的泛化能力较弱。
		
		在scikit-learn包中有工具可以实现数据分离：
		分类问题用StratifiedKFold,     from sklearn.cross_validation import StratifiedKFold;
	    回归问题用KFold,               from sklearn.cross_validation import KFold
	
	
	3.6 特征工程(Feature Engineering)
		除了性别和年龄等明显因素，社会地位等其他因素会影响着存活结果，如：
		(1)Name中可以抓到这样的字眼，来反映乘客的职场或社会地位：['Capt','Col','Major','Dr','Officer','Rev'];
		(2)Cabin中的[a-zA-Z]也可以反映出社会地位；
		(3)Cabin中的[0-9]代表船舱的地理位置；
		(4)SibSp可以算出乘客中同一家庭成员人数的大小。
		
	3.7 基本建模
		(1)常用算法有：
		classification: Random Forest、GBM、Logistic Regression、Naive Bayes、Support Vector Machines、K-Nearest Neighbors……
		Regression:Random Forest、GBM、Linear Regression、Ridge、Lasso、SVR
	
	
		(2)选择多个算法，分别做交叉验证(cross-validation)来评估效果;
			a.k-近邻(KNN, k-Nearest Neighbors)
			b.逻辑回归(LR, Logistic Regression)
			c.朴素贝叶斯分类器(NB, Naive Bayes Classifier)
			d.决策树(DT, Decision Tree)
			e.随即森林(RF, Random Forest)
			f.梯度提升树(GBDT, Gradient Boosting Decision Tree)
			g.支持向量机(SVM, Support Vector Machine)
			
		注：由于k-近邻和支持向量机对数据的scale敏感，所以需要先进行标准化(standard-scaling)
			
		(3)使用集成方法(Ensemble Methods)
		
	3.8 调参
		
		