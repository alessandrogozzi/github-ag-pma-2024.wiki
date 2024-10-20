1. Internal Storage
Internal Storage ukládá data přímo do soukromého prostoru aplikace, který není přístupný jiným aplikacím. Je vhodný pro ukládání citlivých dat a nevyžaduje žádná oprávnění od uživatele. Výhodou je vysoká bezpečnost a omezený přístup pouze pro aplikaci, která data vytvořila.

```
val fileOutput = openFileOutput("filename.txt", Context.MODE_PRIVATE)
fileOutput.write(data.toByteArray())
fileOutput.close()
```

2. External Storage
External Storage umožňuje ukládat data na sdílené úložiště, jako je SD karta, což je vhodné pro média, která mohou být sdílena mezi aplikacemi. Uživatel musí udělit oprávnění k přístupu k tomuto úložišti.

```
val file = File(getExternalFilesDir(null), "filename.txt")
val fileOutput = FileOutputStream(file)
fileOutput.write(data.toByteArray())
fileOutput.close()
```
3. SQLite
SQLite je vestavěná relační databáze, která umožňuje ukládání strukturovaných dat pomocí tabulek a SQL dotazů. Vhodná pro složitější aplikace, které vyžadují práci s relacemi mezi daty.

```
val dbHelper = SQLiteOpenHelper(context, "database.db", null, 1)
val db = dbHelper.writableDatabase
val values = ContentValues().apply { put("column_name", value) }
db.insert("table_name", null, values)
```
4. Room Database
Room je abstrakce nad SQLite, která zjednodušuje práci s databází pomocí objektového mapování a podporuje LiveData. Výhodou je jednodušší implementace a správa dat.
```
@Entity data class User(@PrimaryKey val id: Int, val name: String)
@Dao interface UserDao { @Insert fun insert(user: User) }
val db = Room.databaseBuilder(context, AppDatabase::class.java, "database-name").build()
```

5. Content Providers
Content Providers umožňují aplikacím sdílet data s ostatními aplikacemi přes URI a Content Resolver. Jsou užitečné pro sdílení kontaktů nebo mediálních souborů.

```
val cursor = contentResolver.query(ContactsContract.Contacts.CONTENT_URI, null, null, null, null)
```

6. DataStore
DataStore je moderní úložiště pro malé množství dat, které nahrazuje SharedPreferences. Podporuje asynchronní práci a je vhodné pro ukládání uživatelských preferencí.

```
val dataStore = context.createDataStore(name = "settings")
runBlocking { dataStore.edit { settings -> settings[PreferencesKeys.EXAMPLE] = value } }
```

7. Cloud-based Storage
Cloudové úložiště umožňuje ukládání dat na vzdálené servery, například pomocí Firebase. Vhodné pro zálohování a sdílení dat mezi zařízeními.

```
val storage = Firebase.storage
val storageRef = storage.reference
val fileRef = storageRef.child("filename.txt")
fileRef.putFile(uri)
```


