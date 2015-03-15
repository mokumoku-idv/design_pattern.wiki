# シングルトンパターン
インスタンスを生成するのってメモリ使うので、それをしないための、仕組み
多分一番よく使われるのでは
```
リスト1　StaffListCache.java
/**
* CSVファイルからデータを読み取り、リストの作成を行い
* キャッシュ処理を行うシングルトンクラスです。
*/
public class StaffListCache {

	private static Log log =     LogFactory.getLog(StaffListCache.class);
	private static StaffListCache instance = new StaffListCache();
	private Map stafflistmap = new HashMap();
	private StaffContext context = new StaffContext(
				AnalysisStaffCompanyA.COMPANYCODE_A);

	private StaffListCache() {
	}

	public static StaffListCache getInstance() {

		// オブジェクトを生成するのは、初めの1回
		if (instance == null) {
			instance = new StaffListCache();
		}

		return instance;
	}

	public List getStaffList(String filename) {

	  // ①キャッシュから取り出す
	  List list = (List)stafflistmap.get(filename);
②
	if (list == null) {
		list = new LinkedList();
		FileReader freader;
		try {
			freader = new FileReader(filename + ".csv");
			BufferedReader breader =
					new BufferedReader(freader);

			String line;
			while((line = breader.readLine()) != null) {
				// Staffオブジェクト生成
				list.add(context.getStaff(line));
			}
			stafflistmap.put(filename, list); //キャッシュ
			freader.close();
			System.out.println("ファイルから取得");
		} catch (IOException e) {
			log.error(e.getMessage(), e);
		}

	  } else {
		System.out.println("ファイルから取得");

	  }
	  return list;
	}
}
```
## 使う際の注意点
注意点をつらつらと

### グローバル変数化してしまう
ということは、予想外のところでインスタンスの変数が変わってるということが発生してしまう

### マルチスレッド
　今回の例ではマルチスレッド環境を想定していません。 Webシステムなどでは、複数のスレッドがシングルトンクラスを同時に使用することが頻発します。 そのため、クラス取得メソッド処理内で割り込みが発生することにより、想定しないオブジェクトが生成される可能性があります。
　対応として、クラス取得用のメソッドをsynchronized指定してスレッド間で同期を取らせる必要があります（リスト2）。 ただし、synchronizedは処理速度の低下にもつながりますので注意が必要です。

# 参考
http://www.nulab.co.jp/designPatterns/designPatterns2/designPatterns2-1.html