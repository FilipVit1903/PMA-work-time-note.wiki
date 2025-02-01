# Úvod
**WorkTimeNote** je aplikace pro sledování odpracovaných hodin a výpočtu mzdy. 

Umožňuje:
* Přidávat, upravovat a mazat pracovní záznamy
* Filtrovat výkazy podle dne, týdne, měsíce nebo vlastního výběru
* Automaticky počítat celkový odpracovaný čas
* Vypočítat celkovou mzdu na základě hodinové sazby
* Uložit hodinovou sazbu a filtrovat mzdu za jednotlivé měsíce

Aplikace ukládá data do Firebase Firestore 🚀🔥 a používá SharedPreferences pro uložení hodinové sazby🕜.

## Vytvoření XML layoutu activity_main.xml

V celém projektu budeme využívat co nejvíce ConstrainLayout

Hlavní aktivita bude naše domovská stránka aplikace, budeme zde mít přehled o součtu hodin a výši mzdy za aktuální měsíc, dále zde budeme mít navigační tlačítka na další aktivity. Pro lepší vizuální stránku zde bude také ve spodní třetině obrázek, který se tématicky vztahuje k zaměření aplikace 🦥

```
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:padding="16dp">

    <TextView
        android:id="@+id/tv_app_name"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="WorkTimeChecker"
        android:textSize="20sp"
        android:textStyle="bold"
        android:padding="16sp"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintStart_toStartOf="parent" />

    <androidx.cardview.widget.CardView
        android:id="@+id/card_total_hours"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:backgroundTint="@color/bcg_grey"
        android:layout_marginTop="24dp"
        android:layout_marginHorizontal="6sp"
        app:cardCornerRadius="8dp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@id/tv_app_name">

        <androidx.constraintlayout.widget.ConstraintLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:padding="16dp">

            <TextView
                android:id="@+id/tv_total_hours"
                android:layout_width="0dp"
                android:layout_height="wrap_content"
                android:text="Celkem hodin za měsíc"
                android:textSize="16sp"
                app:layout_constraintEnd_toStartOf="@id/icon_time"
                app:layout_constraintStart_toStartOf="parent"
                app:layout_constraintTop_toTopOf="parent" />

            <ImageView
                android:id="@+id/icon_time"
                android:layout_width="54dp"
                android:layout_height="58dp"
                android:src="@drawable/clock_icon"
                app:layout_constraintEnd_toEndOf="parent"
                app:layout_constraintTop_toTopOf="parent" />

            <TextView
                android:id="@+id/twSumHours"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_marginTop="8dp"
                android:text="Celkem hodiny"
                android:textSize="22dp"
                android:textStyle="bold"
                app:layout_constraintTop_toBottomOf="@+id/tv_total_hours"
                tools:layout_editor_absoluteX="3dp"
                tools:ignore="MissingConstraints" />
        </androidx.constraintlayout.widget.ConstraintLayout>
    </androidx.cardview.widget.CardView>

    <androidx.cardview.widget.CardView
        android:id="@+id/card_total_salary"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="16dp"
        android:backgroundTint="@color/bcg_grey"
        android:layout_marginHorizontal="6sp"
        app:cardCornerRadius="8dp"
        app:layout_constraintTop_toBottomOf="@id/card_total_hours"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent">

        <androidx.constraintlayout.widget.ConstraintLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:padding="16dp">

            <TextView
                android:id="@+id/tv_totaly_salary"
                android:layout_width="0dp"
                android:layout_height="wrap_content"
                android:text="Mzda za měsíc"
                android:textSize="16sp"
                app:layout_constraintStart_toStartOf="parent"
                app:layout_constraintEnd_toStartOf="@id/icon_money"
                app:layout_constraintTop_toTopOf="parent" />

            <ImageView
                android:id="@+id/icon_money"
                android:layout_width="60dp"
                android:layout_height="59dp"
                android:src="@drawable/wallet_icon"
                app:layout_constraintEnd_toEndOf="parent"
                app:layout_constraintTop_toTopOf="parent" />

            <TextView
                android:id="@+id/tvTotalSalary"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_marginTop="8dp"
                android:text="Celkem mzda"
                android:textSize="22dp"
                android:textStyle="bold"
                app:layout_constraintStart_toStartOf="parent"
                app:layout_constraintTop_toBottomOf="@+id/tv_totaly_salary" />
        </androidx.constraintlayout.widget.ConstraintLayout>
    </androidx.cardview.widget.CardView>

    <Button
        android:id="@+id/btn_add_record"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginTop="16dp"
        android:text="Přidat výkaz"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@id/card_total_salary" />

    <LinearLayout
        android:id="@+id/linearLayout"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="16dp"
        android:orientation="horizontal"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@id/btn_add_record">

        <Button
            android:id="@+id/btn_view_records"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:layout_marginEnd="10sp"
            android:text="Výkazy" />

        <Button
            android:id="@+id/btn_view_salary"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_marginStart="10sp"
            android:layout_weight="1"
            android:text="Mzda" />
    </LinearLayout>

    <ImageView
        android:id="@+id/imageView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="68dp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="1.0"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/linearLayout"
        app:srcCompat="@drawable/sloth" />


</androidx.constraintlayout.widget.ConstraintLayout>

```

## Layout pro položku výkazu item_record.xml

Nyní si vytvoříme layout pro výkaz. Výkaz bude obsahovat název činnosti, datum, čas začátku a konce, odpracovaný čas (bude se počítat automaticky později) a volitelnou poznámku. Dále zde také bude ikonka pro editaci výkazu.

```
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:padding="16sp"
    android:layout_marginBottom="10sp"
    android:background="@color/bcg_grey">
    
    <TextView
        android:id="@+id/tv_activity_name"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:text="Programování aplikace"
        android:textStyle="bold"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toStartOf="@id/tv_duration" />
    
    <TextView
        android:id="@+id/tv_duration"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginEnd="64dp"
        android:text="1:33"
        android:textSize="20sp"
        android:textStyle="bold"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <TextView
        android:id="@+id/tv_date"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:text="12.11.2024"
        app:layout_constraintTop_toBottomOf="@id/tv_activity_name"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toStartOf="@id/tv_time_range" />
    
    <TextView
        android:id="@+id/tv_time_range"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginEnd="64dp"
        android:text="12:30 - 14:03"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintTop_toBottomOf="@id/tv_duration" />

    <ImageButton
        android:id="@+id/btn_edit"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:src="@drawable/edit_icon"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        android:background="?attr/selectableItemBackground" />
</androidx.constraintlayout.widget.ConstraintLayout>

```
## Založení a inicializace Firebase 🔥

Vytvoříme si dataclass soubor WorkRecord, kde budeme inicializovat data z databáze do aplikace. Každá položka databáze musí být správný datový typ, v našep případě string, a nastavenou defaultní hodnotu. Dle toho si založíme i první záznam v databázi.

Detailní obecné založení Cloudové databáze Firestore je popsáno zde https://github.com/zizanek/github-tz-pma-2024/wiki/Shared-Tast-List-%E2%80%90-Firestore-app-%E2%80%90-03

```
data class WorkRecord(
    val id: String = "",
    val activityName: String = "",
    val startTime: String = "",
    val endTime: String = "",
    val duration: String = "",
    val date: String = "",
    val note: String = ""
)
```

## Vytvoření záznamu v aplikaci

Jako první si musíme vytvořit layout se vstupy pro záznam

```
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:padding="16dp">
    
    <TextView
        android:id="@+id/tv_add_record_title"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Přidat výkaz"
        android:textSize="20sp"
        android:textStyle="bold"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintStart_toStartOf="parent" />

      <com.google.android.material.textfield.TextInputLayout
        android:id="@+id/til_activity_name"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="16dp"
        app:layout_constraintTop_toBottomOf="@id/tv_add_record_title"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent">

        <com.google.android.material.textfield.TextInputEditText
            android:id="@+id/et_activity_name"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:background="@color/bcg_grey"
            android:hint="Název činnosti" />
    </com.google.android.material.textfield.TextInputLayout>

     <com.google.android.material.textfield.TextInputLayout
        android:id="@+id/til_start_time"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginTop="16dp"
        app:layout_constraintTop_toBottomOf="@id/til_activity_name"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toStartOf="@id/til_end_time">

        <com.google.android.material.textfield.TextInputEditText
            android:id="@+id/et_start_time"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:background="@color/bcg_grey"

            android:hint="Začátek výkazu"
            android:focusable="false"
            android:clickable="true" />
    </com.google.android.material.textfield.TextInputLayout>

      <com.google.android.material.textfield.TextInputLayout
        android:id="@+id/til_end_time"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginStart="8dp"
        android:layout_marginTop="16dp"
        app:layout_constraintTop_toBottomOf="@id/til_activity_name"
        app:layout_constraintStart_toEndOf="@id/til_start_time"
        app:layout_constraintEnd_toEndOf="parent">

        <com.google.android.material.textfield.TextInputEditText
            android:id="@+id/et_end_time"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="Konec výkazu"
            android:background="@color/bcg_grey"
            android:focusable="false"
            android:clickable="true" />
    </com.google.android.material.textfield.TextInputLayout>

    <com.google.android.material.textfield.TextInputLayout
        android:id="@+id/til_date"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginTop="16dp"
        app:layout_constraintTop_toBottomOf="@id/til_start_time"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toStartOf="@id/til_note">

        <com.google.android.material.textfield.TextInputEditText
            android:id="@+id/et_date"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="Datum"
            android:background="@color/bcg_grey"
            android:focusable="false"
            android:clickable="true" />
    </com.google.android.material.textfield.TextInputLayout>

    <com.google.android.material.textfield.TextInputLayout
        android:id="@+id/til_note"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginStart="8dp"
        android:layout_marginTop="16dp"
        app:layout_constraintTop_toBottomOf="@id/til_end_time"
        app:layout_constraintStart_toEndOf="@id/til_date"
        app:layout_constraintEnd_toEndOf="parent">

        <com.google.android.material.textfield.TextInputEditText
            android:id="@+id/et_note"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:background="@color/bcg_grey"
            android:hint="Poznámka" />
    </com.google.android.material.textfield.TextInputLayout>

    <Button
        android:id="@+id/btn_add_record"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="24dp"
        android:text="Přidat"
        app:layout_constraintTop_toBottomOf="@id/til_note"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />

    <Button
        android:id="@+id/btnHomepage"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginTop="320dp"
        android:text="Zpět"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="1.0"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@id/btn_add_record" />
</androidx.constraintlayout.widget.ConstraintLayout>

```

Pro funkčnost si vytvoříme soubor activity_add_record

Pod init binding activity si inicailuzjeme Firebase databázi pomocí proměnné _db_

```
 private val db = FirebaseFirestore.getInstance() 
```

Dále potřebujeme proměnné pro datum, začátek a konec výkazu

```
private var selectedDate = ""
private var startTime = ""
private var endTime = ""
```
Pro čas a datum budeme využívat přímé komponenty, ne pouze čistý textový input. to nám zajistí částečnou validitu vstupních dat.

Přidáme funkci `showDatePickerDialog`
```
private fun showDatePickerDialog() {
        val calendar = Calendar.getInstance()

        // Nastavíme dnešní datum na půlnoc, aby porovnání bylo správné
        val today = Calendar.getInstance().apply {
            set(Calendar.HOUR_OF_DAY, 0)
            set(Calendar.MINUTE, 0)
            set(Calendar.SECOND, 0)
            set(Calendar.MILLISECOND, 0)
        }

        // Nastavíme datum 3 dny zpět na půlnoc, jinak bychom si nemohli vykázat aktuální den
        val threeDaysAgo = Calendar.getInstance().apply {
            add(Calendar.DAY_OF_YEAR, -3)
            set(Calendar.HOUR_OF_DAY, 0)
            set(Calendar.MINUTE, 0)
            set(Calendar.SECOND, 0)
            set(Calendar.MILLISECOND, 0)
        }

        val datePicker = DatePickerDialog(this, { _, year, month, day ->
            val selectedDateCalendar = Calendar.getInstance().apply {
                set(year, month, day)
                set(Calendar.HOUR_OF_DAY, 0)
                set(Calendar.MINUTE, 0)
                set(Calendar.SECOND, 0)
                set(Calendar.MILLISECOND, 0)
            }

            when {
                selectedDateCalendar.before(threeDaysAgo) -> {
                    Toast.makeText(this, "Nelze zadat datum starší než 3 dny.", Toast.LENGTH_LONG).show()
                }
                selectedDateCalendar.after(today) -> {
                    Toast.makeText(this, "Nelze zadat budoucí datum.", Toast.LENGTH_LONG).show()
                }
                else -> {
                    // Formátujeme datum správně
                    selectedDate = SimpleDateFormat("dd.MM.yyyy", Locale.getDefault()).format(selectedDateCalendar.time)
                    binding.etDate.setText(selectedDate)
                }
            }
        }, today.get(Calendar.YEAR), today.get(Calendar.MONTH), today.get(Calendar.DAY_OF_MONTH))

        //Opravené omezení: Pouze poslední 3 dny a dnešek
        datePicker.datePicker.minDate = threeDaysAgo.timeInMillis
        datePicker.datePicker.maxDate = today.timeInMillis // Dnešní den je povolen
        datePicker.show()
    }
```
Přidáme funkci `showTimePickerDialog`

Díky ní budeme moci vybrat čas přímo z komponenty a bude se moci vykazovat po 5 minutách.

```
private fun showTimePickerDialog(editText: com.google.android.material.textfield.TextInputEditText) {
        val calendar = Calendar.getInstance()
        val timePicker = TimePickerDialog(this, { _, hour, minute ->
            val formattedTime = String.format("%02d:%02d", hour, minute)
            editText.setText(formattedTime)

            // Uložíme vybraný čas
            if (editText.id == binding.etStartTime.id) {
                startTime = formattedTime
            } else {
                endTime = formattedTime
            }
        }, calendar.get(Calendar.HOUR_OF_DAY), calendar.get(Calendar.MINUTE), true)

        timePicker.show()
    }
```

Musíme také každému inputu nastavit obsluhu. Používáme binding přístup a každé políčko napojíme na příslušnou část funkce. Také zde přidáme samotné uložení do Firestore 🔥

```
  // Výběr data (správně připojeno k showDatePickerDialog)
        binding.etDate.setOnClickListener { showDatePickerDialog() }

        // Výběr času začátku
        binding.etStartTime.setOnClickListener {
            showTimePickerDialog(binding.etStartTime)
        }

        // Výběr času konce
        binding.etEndTime.setOnClickListener {
            showTimePickerDialog(binding.etEndTime)
        }

        // Uložení záznamu
        binding.btnAddRecord.setOnClickListener {
            val activityName = binding.etActivityName.text.toString()
            val note = binding.etNote.text.toString()

            // Kontrola povinných polí
            if (activityName.isEmpty() || startTime.isEmpty() || endTime.isEmpty() || selectedDate.isEmpty()) {
                Toast.makeText(this, "Vyplňte všechna povinná pole!", Toast.LENGTH_SHORT).show()
                return@setOnClickListener
            }

            // Vytvoření záznamu
            val record = hashMapOf(
                "activityName" to activityName,
                "startTime" to startTime,
                "endTime" to endTime,
                "date" to selectedDate,
                "note" to note
            )

            // Uložení do Firestore
            db.collection("workRecords")
                .add(record)
                .addOnSuccessListener {
                    Toast.makeText(this, "Výkaz byl úspěšně uložen!", Toast.LENGTH_LONG).show()
                    finish() // Ukončení aktivity po úspěšném uložení
                }
                .addOnFailureListener { e ->
                    Toast.makeText(this, "Chyba při ukládání: ${e.message}", Toast.LENGTH_LONG).show()
                }
        }
```

