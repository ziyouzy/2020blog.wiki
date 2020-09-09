### 源代码存在于：
>https://github.com/spf13/viper/blob/master/viper.go
### 在第62行实例化了viper实体:
    var v *Viper
### 在第800行左右存在这书写模式的鲜明体现：
    func GetString(key string) string { return v.GetString(key) }
    func (v *Viper) GetString(key string) string {
	return cast.ToString(v.Get(key))
    }

    // GetBool returns the value associated with the key as a boolean.
    func GetBool(key string) bool { return v.GetBool(key) }
    func (v *Viper) GetBool(key string) bool {
	return cast.ToBool(v.Get(key))
    }

    // GetInt returns the value associated with the key as an integer.
    func GetInt(key string) int { return v.GetInt(key) }
    func (v *Viper) GetInt(key string) int {
	return cast.ToInt(v.Get(key))
    }

    // GetInt32 returns the value associated with the key as an integer.
    func GetInt32(key string) int32 { return v.GetInt32(key) }
    func (v *Viper) GetInt32(key string) int32 {
	return cast.ToInt32(v.Get(key))
    }


    // GetFloat64 returns the value associated with the key as a float64.
    func GetFloat64(key string) float64 { return v.GetFloat64(key) }
    func (v *Viper) GetFloat64(key string) float64 {
	    return cast.ToFloat64(v.Get(key))
    }

    // GetTime returns the value associated with the key as time.
    func GetTime(key string) time.Time { return v.GetTime(key) }
    func (v *Viper) GetTime(key string) time.Time {
	return cast.ToTime(v.Get(key))
    }


    // GetIntSlice returns the value associated with the key as a slice of int values.
    func GetIntSlice(key string) []int { return v.GetIntSlice(key) }
    func (v *Viper) GetIntSlice(key string) []int {
	return cast.ToIntSlice(v.Get(key))
    }
### 第一个感觉是这样写以后就不用费尽心思去找如"func GetIntSlice(key string) []int { return v.GetIntSlice(key) }"这个函数是怎么实现的了
### 同时，个人分析这么写最重要的目的是为了实现一种对包使用者来说更为简单的使用方式:
>比如说，当引入包后，就出是化了Viper实体，同时如果包名是viper，则可以直接通过viper.GetIntSlice("传入参数")的方式使用某个功能
>而不用采用viper.V.GetIntSlice("传入参数")的方式
>也就是真正做到了"包"既是实体的逻辑意义
>这会带来一种非常优雅的感觉
### 回顾源妹的项目cn/test/dao/UserDaoTest.java:
    package cn.test.dao;

    import cn.dao.IUserDao;
    import cn.dao.impl.UserDaoImpl;//重点1
    import cn.entity.User;


    public class UserDaoTest {
        public static void main(String[] args) {
            UserDaoTest userDaoTest = new UserDaoTest();
            userDaoTest.testSelectUserById();
        }

        IUserDao userDao = new UserDaoImpl();//重点2

        public void testSelectUserById(){
            User user = userDao.selectUserById(2);
            System.out.println(user);
        }
    }
### 而"import cn.dao.impl.UserDaoImpl.java"包的目标结构体则是这样的：
    public class UserListDaoImpl implements IUserListDao {
        @Override
        public List<User> selectUsers() {
             // 初始化一个 返回给调用者的集合
            List<User> list = new ArrayList<>();
            // 循环数据源中的数据，把每一个数据获取出来
            for(User user: UserList.users){
                // 创建一个新的对象，将数据源的数据，拿出来
                User user1 = new User(user.getId(),
                    user.getUsername(),
                    user.getPassword(),
                    user.getNickname(),
                    user.getAge(),
                    user.getCity());
            // 将新的数据，放入到返回的集合中
            list.add(user1);
        }
        return list;
    }
### 可以看到，在写java代码时，当引入一个包，如果.java文件名与文件内所书写的类名一样，则首先用new进行创建，之后和c++的类采用同样的方式使用即可
### 虽然go语言中引入包后，如果包本身会实现某个实体则可以不做类似new的相关操作直接使用，尽管很省事少了一步，但是却不够优雅：
>如上面举例viper.V.GetIntSlice()
### 但是通过viper作者的方式则可以弥补这一问题，最终回归了：
>viper.GetIntSlice()
### java中的new操作可以给类起名字（属于某个结构体实例化时起变量名）
### golang中则可以在引入包时起名字(属于引入某个包时给这个包起别名)

### ====
### 再观察517行的例子:
    func AddSecureRemoteProvider(provider, endpoint, path, secretkeyring string) error {
	return v.AddSecureRemoteProvider(provider, endpoint, path, secretkeyring)
    }

    func (v *Viper) AddSecureRemoteProvider(provider, endpoint, path, secretkeyring string) error {
	if !stringInSlice(provider, SupportedRemoteProviders) {
		return UnsupportedRemoteProviderError(provider)
	}
	if provider != "" && endpoint != "" {
		jww.INFO.Printf("adding %s:%s to remote provider list", provider, endpoint)
		rp := &defaultRemoteProvider{
			endpoint:      endpoint,
			provider:      provider,
			path:          path,
			secretKeyring: secretkeyring,
		}
		if !v.providerPathExists(rp) {//重点1
			v.remoteProviders = append(v.remoteProviders, rp)
		}
	}
	return nil
    }

    func (v *Viper) providerPathExists(p *defaultRemoteProvider) bool {//重点2
	for _, y := range v.remoteProviders {
		if reflect.DeepEqual(y, p) {
			return true
		}
	}
	return false
    }
### 可以看到，如果实体的某一个公有方法需要一个不希望暴露给外部(私有)的功能（方法），则这个私有方法要紧跟着这个公有方法，从而才可以不乱，需要查看源代码时才比较会省心，省精力
# 似乎这里引出了一个代码的书写约定（没有这个约定，是我想错了）：
>比如func (v *Viper)providerPathExistszhe()这个方法，他紧跟着func(v *Viper) AddSecureRemoteProvider()并不能说明什么问题
>而因为func (v *Viper)providerPathExistszhe()出现在了此处（540行），所以在540行之后就禁止再去使用func (v *Viper)providerPathExistszhe()这个方法了
>这样也可以让需要查看源代码时才比较会省心，省精力
# 然而在552行的searchMap方法，作者打破了这个约定（在1042行也被使用）
### 也就是说，功能高度相关的一类方法还是尽量写在一起，还是这样比较方便以后查阅
### ====
### 我需要休息一会了，感觉好累。
### 我在寻找那些公共函数下衔接公共方法下再衔接私有方法的代码段（三者重名，如func GetIt()->(this *viper)func GetIt()->(this *viper)func getIt() ）
### 其实也不用找了，这种情况只是用来说明getIt()函数绝对存在被其他代码段位置（其他方法）调用的情况
### 而上面的只存在大写，则说明该方法绝对不会被其他方法调用（！！！已确认，这个成立！！！）
### 但是他可能会存在同名且小写的变量(如"getIt bool")，作为Viper实体的内部字段，同时会再(this *viper)func getIt()内部被调用,具体举例：
### 首先Viper结构体内的allowEmptyEnv bool字段（也就是后面的v.allowEmptyEnv）
### 其存在相关函数以及结构体的关联方法(436行)：
    // AllowEmptyEnv tells Viper to consider set,
    // but empty environment variables as valid values instead of falling back.
    // For backward compatibility reasons this is false by default.
    func AllowEmptyEnv(allowEmptyEnv bool) { v.AllowEmptyEnv(allowEmptyEnv) }
    func (v *Viper) AllowEmptyEnv(allowEmptyEnv bool) {
        v.allowEmptyEnv = allowEmptyEnv
    }
### 书写思路也是在于，虽然重名了，但是也可以把“某件事说清楚”，或者说，重名比不重名更能说情某件事，或者更能说明白写这几行代码是想要做什么
### 回到上面，再次提醒自己一件事：
# 一个结构体自身的方法只会有两种情况：
# 一种是绝对会被其他方法调用
# 一种是绝对不会
# 我们通过“只存在一个首字母大写的方法”与"同时存在首字母大写，首字母小写，但名字相同"
# 这两种格式100%去加以区分
# 从而让查看源代码时才比较会省心，省精力