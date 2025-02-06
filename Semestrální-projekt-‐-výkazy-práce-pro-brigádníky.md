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
## Seznam výkazů

Nyní už můžeme výkazy přidávat, vytvoříme si layout `activity_records` pro seznam výkazů.

Rovnou si v layoutu vytvoříme i tlačítka, která nám poté budou fungovat jako filtr výkazů.

```
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:padding="16sp">

    <com.google.android.flexbox.FlexboxLayout
        android:id="@+id/flexFilter"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:background="@color/bcg_grey"
        android:padding="8dp"
        app:flexWrap="wrap"
        app:justifyContent="center"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        tools:ignore="MissingConstraints">

        <TextView
            android:id="@+id/btn_today"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_margin="4dp"
            android:background="@drawable/tab_default_background"
            android:padding="12dp"
            android:text="Dnes"
            android:textColor="@color/black"
            android:textSize="14sp" />

        <TextView
            android:id="@+id/btn_this_week"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_margin="4dp"
            android:background="@drawable/tab_default_background"
            android:padding="12dp"
            android:text="Tento týden"
            android:textColor="@color/black"
            android:textSize="14sp" />

        <TextView
            android:id="@+id/btn_this_month"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_margin="4dp"
            android:background="@drawable/tab_default_background"
            android:padding="12dp"
            android:text="Tento měsíc"
            android:textColor="@color/black"
            android:textSize="14sp" />

        <TextView
            android:id="@+id/btn_select_date"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_margin="4dp"
            android:background="@drawable/tab_default_background"
            android:padding="12dp"
            android:text="Vybrat datum"
            android:textColor="@color/black"
            android:textSize="14sp" />

        <TextView
            android:id="@+id/btn_select_month"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_margin="4dp"
            android:background="@drawable/tab_default_background"
            android:padding="12dp"
            android:text="Vybrat měsíc"
            android:textColor="@color/black"
            android:textSize="14sp" />
    </com.google.android.flexbox.FlexboxLayout>
    
    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/recyclerViewRecords"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_marginTop="22sp"
        app:layout_constraintTop_toBottomOf="@id/flexFilter"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintBottom_toBottomOf="parent" />

    <Button
        android:id="@+id/btnHomepage"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginTop="536dp"
        android:text="Zpět"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.0"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@id/flexFilter" />

</androidx.constraintlayout.widget.ConstraintLayout>

```

Potřebujeme si vytvořit vytvořit adapter pro výkazy `RecordsAdapter`

```
package com.example.work_time_note

import android.view.LayoutInflater
import android.view.ViewGroup
import androidx.recyclerview.widget.RecyclerView
import com.example.work_time_note.databinding.ItemRecordBinding

class RecordsAdapter(
    private val records: List<WorkRecord>, 
    private val onEditClick: (WorkRecord) -> Unit, 
) : RecyclerView.Adapter<RecordsAdapter.RecordViewHolder>() {

    // ViewHolder pro položku seznamu
    class RecordViewHolder(val binding: ItemRecordBinding) : RecyclerView.ViewHolder(binding.root)

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): RecordViewHolder {
        
        val binding = ItemRecordBinding.inflate(LayoutInflater.from(parent.context), parent, false)
        return RecordViewHolder(binding)
    }

    override fun onBindViewHolder(holder: RecordViewHolder, position: Int) {
        val record = records[position] 

        with(holder.binding) {
            
            tvActivityName.text = record.activityName
            tvDate.text = record.date
            tvDuration.text = record.duration
            tvTimeRange.text = "${record.startTime} - ${record.endTime}"
            
            btnEdit.setOnClickListener {
                onEditClick(record) 
            }

        }
    }

    override fun getItemCount(): Int = records.size // Počet položek v seznamu
}

```
Logiku a funkčnost pro filtrování a výpočet délky práce budeme dělat v souboru `activity_records.kt`

Popíšeme si zde jednotlivé funkce a na konec si dáme celý kód. 

Funkce `setFilterButton` částečně obshlujuje filtrační tlačítka, že mění jejich vzhled. Pokud je tlačítko aktivní, barva písma se změní na bílou a pozadí na brandovou zelenou.
```
//Metoda pro nastavení tlačítek pro filtrování
    private fun setFilterButton(button: TextView, action: () -> Unit) {
        button.setOnClickListener {
            // Vrácení barvy textu u předchozího aktivního tlačítka
            activeButton?.let {
                it.setBackgroundResource(R.drawable.tab_default_background)
                it.setTextColor(resources.getColor(R.color.black, theme)) // Neaktivní text na černou
            }

            // Nastavení stylu a barvy textu pro aktuální tlačítko
            button.setBackgroundResource(R.drawable.tab_active_background)
            button.setTextColor(resources.getColor(R.color.white, theme)) // Aktivní text na bílou
            activeButton = button

            // Spuštění akce
            action()
        }
    }
```

K tomu abychom mohli výkaz upravovat, potřebujeme funkci `openEditRecordActivity` která nás pošle na aktivitu, kde se výkazy upravují (je v toturiálu později)
```
    //Metoda pro otevření aktivity pro úpravu výkazu
    private fun openEditRecordActivity(record: WorkRecord) {
        val intent = android.content.Intent(this, ActivityEditRecord::class.java).apply {
            putExtra("recordId", record.id)
            putExtra("activityName", record.activityName)
            putExtra("startTime", record.startTime)
            putExtra("endTime", record.endTime)
            putExtra("date", record.date)
            putExtra("note", record.note)
        }
        startActivity(intent)
    }
```

Funkce `loadRecordsForToday `nám zobrazí aktivty vykázané aktuální den
```
    //Filtrování dnešních záznamů
    private fun loadRecordsForToday() {
        val today = SimpleDateFormat("dd.MM.yyyy", Locale.getDefault()).format(Date())
        filterRecords { it.date == today }
    }
```

Funkce `loadRecordsForThisWeek `nám zobrazí aktivty vykázané aktuální týden
```
    //Filtrování výkazů za aktuální týden
    private fun loadRecordsForThisWeek() {
        val calendar = Calendar.getInstance()
        calendar.set(Calendar.DAY_OF_WEEK, Calendar.MONDAY)
        val weekStart = calendar.time

        calendar.add(Calendar.DAY_OF_WEEK, 6)
        val weekEnd = calendar.time

        val dateFormat = SimpleDateFormat("dd.MM.yyyy", Locale.getDefault())
        dateFormat.timeZone = TimeZone.getTimeZone("Europe/Prague") // Nastavení časového pásma

        filterRecords { record ->
            try {
                val recordDate = dateFormat.parse(record.date)
                recordDate != null && recordDate in weekStart..weekEnd
            } catch (e: Exception) {
                Log.e("LoadRecordsForThisWeek", "Chyba při parsování datumu: ${e.message}", e)
                false
            }
        }
    }
```

Funkce `loadRecordsForThisMonth `nám zobrazí aktivty vykázané za aktuální měsíc
```
    //Filtrování výkazů za aktuální měsíc
    private fun loadRecordsForThisMonth() {
        val calendar = Calendar.getInstance()

        // První den aktuálního měsíce
        calendar.set(Calendar.DAY_OF_MONTH, 1)
        val monthStart = SimpleDateFormat("MM.yyyy", Locale.getDefault()).format(calendar.time)

        // Debugging
        Log.d("LoadRecordsForThisMonth", "Filtrovaný měsíc: $monthStart")

        filterRecords { record ->
            try {
                val recordMonth = record.date.substring(3) // Získáme "MM.yyyy"
                Log.d("LoadRecordsForThisMonth", "Záznam datum: ${record.date}, extrahovaný měsíc: $recordMonth")
                recordMonth == monthStart
            } catch (e: Exception) {
                Log.e("LoadRecordsForThisMonth", "Chyba při filtrování: ${e.message}", e)
                false
            }
        }
    }
```

Funkce `showDatePickerDialog` nám zobrazí výkazy vykázané dle zvoleného datumu
```
    //Výběr konkrétního data
    private fun showDatePickerDialog() {
        val calendar = Calendar.getInstance()

        val datePicker = DatePickerDialog(this, { _, year, month, day ->
            val dateFormat = SimpleDateFormat("dd.MM.yyyy", Locale.getDefault())
            dateFormat.timeZone = TimeZone.getTimeZone("Europe/Prague") // Nastavení časového pásma

            val selectedDate = dateFormat.format(Calendar.getInstance().apply {
                set(year, month, day)
            }.time)

            filterRecords { it.date == selectedDate }
        }, calendar.get(Calendar.YEAR), calendar.get(Calendar.MONTH), calendar.get(Calendar.DAY_OF_MONTH))

        datePicker.show()
    }
```

Funkce `showMonthPickerDialog` nám zobrazí výkazy vykázané dle zvoleného měsíce v roce
```
    //Výběr měsíce pro filtrování
    private fun showMonthPickerDialog() {
        val months = arrayOf(
            "Leden", "Únor", "Březen", "Duben", "Květen", "Červen",
            "Červenec", "Srpen", "Září", "Říjen", "Listopad", "Prosinec"
        )

        val builder = AlertDialog.Builder(this)
        builder.setTitle("Vyberte měsíc")
        builder.setItems(months) { _, which ->
            val selectedMonth = String.format("%02d", which + 1) // Převede na "01", "02", atd.
            val currentYear = Calendar.getInstance().get(Calendar.YEAR)
            val selectedMonthYear = "$selectedMonth.$currentYear"

            // Debugging
            Log.d("ShowMonthPickerDialog", "Vybraný měsíc: $selectedMonthYear")

            filterRecords { record ->
                try {
                    val recordMonth = record.date.substring(3) // Extrahuje "MM.yyyy"
                    Log.d("ShowMonthPickerDialog", "Záznam datum: ${record.date}, extrahovaný měsíc: $recordMonth")
                    recordMonth == selectedMonthYear
                } catch (e: Exception) {
                    Log.e("ShowMonthPickerDialog", "Chyba při filtrování: ${e.message}", e)
                    false
                }
            }
        }
        builder.show()
    }
```

Funcke `filterRecords` nám zajištuje celkové filtrování v záznamech databáze. 
```
    //Univerzální filtrovací metoda
    private fun filterRecords(predicate: (WorkRecord) -> Boolean) {
        val dateFormat = SimpleDateFormat("dd.MM.yyyy", Locale.getDefault())
        dateFormat.timeZone = TimeZone.getTimeZone("Europe/Prague") // Nastavení časového pásma

        db.collection("workRecords")
            .get()
            .addOnSuccessListener { result ->
                records.clear()
                for (document in result) {
                    try {
                        val dateString = document.getString("date") // Načteme datum jako String
                        if (dateString == null) {
                            Log.e("FilterRecords", "Chyba: datum nenalezeno u záznamu ${document.id}")
                            continue
                        }

                        val record = WorkRecord(
                            id = document.id,
                            activityName = document.getString("activityName") ?: "",
                            startTime = document.getString("startTime") ?: "",
                            endTime = document.getString("endTime") ?: "",
                            duration = calculateDuration(
                                document.getString("startTime") ?: "",
                                document.getString("endTime") ?: ""
                            ),
                            date = dateString, // Používáme naformátované datum
                            note = document.getString("note") ?: ""
                        )

                        if (predicate(record)) {
                            records.add(record)
                        }
                    } catch (e: Exception) {
                        Log.e("FilterRecords", "Chyba při zpracování záznamu: ${e.message}", e)
                    }
                }
                adapter.notifyDataSetChanged()
            }
            .addOnFailureListener { e ->
                Log.e("FilterRecords", "Chyba při načítání dat: ${e.message}", e)
                Toast.makeText(this, "Chyba při načítání dat.", Toast.LENGTH_LONG).show()
            }
    }
```

Aplikace pracuje s odpracovaným časem a ten se nám počítá automaticky funkcí `calculateDuration`
```
    //Výpočet délky trvání práce
    private fun calculateDuration(startTime: String, endTime: String): String {
        return try {
            val format = SimpleDateFormat("HH:mm", Locale.getDefault())
            val start = format.parse(startTime)
            val end = format.parse(endTime)
            if (start != null && end != null) {
                val diff = end.time - start.time
                val hours = diff / (1000 * 60 * 60)
                val minutes = (diff % (1000 * 60 * 60)) / (1000 * 60)
                String.format("%02d:%02d h", hours, minutes)
            } else {
                "N/A"
            }
        } 
    }
```

Do metody onCreate je potřeba přidat obsluhu adapteru RecyclerView, přiřazení filtrovacích funkcí příslušným tlačítkům

```
 // Adapter pro RecyclerView
        adapter = RecordsAdapter(
            records,
            onEditClick = { record -> openEditRecordActivity(record) },
        )
        binding.recyclerViewRecords.layoutManager = LinearLayoutManager(this)
        binding.recyclerViewRecords.adapter = adapter
```

Dále přidáme obsluhu tlačítek pro filtraci, každému tlačítku přiřadíme příslušnou filtrační funkci 

```
// Nastavení tlačítek pro filtrování
        setFilterButton(binding.btnToday) { loadRecordsForToday() }
        setFilterButton(binding.btnThisWeek) { loadRecordsForThisWeek() }
        setFilterButton(binding.btnThisMonth) { loadRecordsForThisMonth() }
        setFilterButton(binding.btnSelectDate) { showDatePickerDialog() }
        setFilterButton(binding.btnSelectMonth) { showMonthPickerDialog() }
```

### Kompletní kód activity_records.kt


```
package com.example.work_time_note

import android.app.DatePickerDialog
import android.app.AlertDialog
import android.content.Intent
import android.os.Bundle
import android.util.Log
import android.widget.TextView
import android.widget.Toast
import androidx.appcompat.app.AppCompatActivity
import androidx.compose.material3.Tab
import androidx.core.graphics.toColorInt
import androidx.recyclerview.widget.LinearLayoutManager
import com.example.work_time_note.databinding.ActivityRecordsBinding
import com.google.firebase.firestore.FirebaseFirestore
import java.text.SimpleDateFormat
import com.google.android.material.tabs.TabLayout
import java.util.*

class ActivityRecords : AppCompatActivity() {

    private lateinit var binding: ActivityRecordsBinding
    private val db = FirebaseFirestore.getInstance()
    private val records = mutableListOf<WorkRecord>()
    private lateinit var adapter: RecordsAdapter
    private var activeButton: TextView? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // Binding
        binding = ActivityRecordsBinding.inflate(layoutInflater)
        setContentView(binding.root)

        // Adapter pro RecyclerView
        adapter = RecordsAdapter(
            records,
            onEditClick = { record -> openEditRecordActivity(record) },
        )
        binding.recyclerViewRecords.layoutManager = LinearLayoutManager(this)
        binding.recyclerViewRecords.adapter = adapter

        // Nastavení tlačítek pro filtrování
        setFilterButton(binding.btnToday) { loadRecordsForToday() }
        setFilterButton(binding.btnThisWeek) { loadRecordsForThisWeek() }
        setFilterButton(binding.btnThisMonth) { loadRecordsForThisMonth() }
        setFilterButton(binding.btnSelectDate) { showDatePickerDialog() }
        setFilterButton(binding.btnSelectMonth) { showMonthPickerDialog() }

        // Výchozí zobrazení: Dnes
        binding.btnToday.performClick()

        binding.btnHomepage.setOnClickListener {
            val intent = Intent(this, MainActivity::class.java)
            startActivity(intent)
        }

    }

    //Metoda pro nastavení tlačítek pro filtrování
    private fun setFilterButton(button: TextView, action: () -> Unit) {
        button.setOnClickListener {
            // Vrácení barvy textu u předchozího aktivního tlačítka
            activeButton?.let {
                it.setBackgroundResource(R.drawable.tab_default_background)
                it.setTextColor(resources.getColor(R.color.black, theme)) // Neaktivní text na černou
            }

            // Nastavení stylu a barvy textu pro aktuální tlačítko
            button.setBackgroundResource(R.drawable.tab_active_background)
            button.setTextColor(resources.getColor(R.color.white, theme)) // Aktivní text na bílou
            activeButton = button

            // Spuštění akce
            action()
        }
    }

    //Metoda pro otevření aktivity pro úpravu výkazu
    private fun openEditRecordActivity(record: WorkRecord) {
        val intent = android.content.Intent(this, ActivityEditRecord::class.java).apply {
            putExtra("recordId", record.id)
            putExtra("activityName", record.activityName)
            putExtra("startTime", record.startTime)
            putExtra("endTime", record.endTime)
            putExtra("date", record.date)
            putExtra("note", record.note)
        }
        startActivity(intent)
    }

    //Filtrování dnešních záznamů
    private fun loadRecordsForToday() {
        val today = SimpleDateFormat("dd.MM.yyyy", Locale.getDefault()).format(Date())
        filterRecords { it.date == today }
    }

    //Filtrování výkazů za aktuální týden
    private fun loadRecordsForThisWeek() {
        val calendar = Calendar.getInstance()
        calendar.set(Calendar.DAY_OF_WEEK, Calendar.MONDAY)
        val weekStart = calendar.time

        calendar.add(Calendar.DAY_OF_WEEK, 6)
        val weekEnd = calendar.time

        val dateFormat = SimpleDateFormat("dd.MM.yyyy", Locale.getDefault())
        dateFormat.timeZone = TimeZone.getTimeZone("Europe/Prague") // Nastavení časového pásma

        filterRecords { record ->
            try {
                val recordDate = dateFormat.parse(record.date)
                recordDate != null && recordDate in weekStart..weekEnd
            } catch (e: Exception) {
                Log.e("LoadRecordsForThisWeek", "Chyba při parsování datumu: ${e.message}", e)
                false
            }
        }
    }

    //Filtrování výkazů za aktuální měsíc
    private fun loadRecordsForThisMonth() {
        val calendar = Calendar.getInstance()

        // První den aktuálního měsíce
        calendar.set(Calendar.DAY_OF_MONTH, 1)
        val monthStart = SimpleDateFormat("MM.yyyy", Locale.getDefault()).format(calendar.time)

        // Debugging
        Log.d("LoadRecordsForThisMonth", "Filtrovaný měsíc: $monthStart")

        filterRecords { record ->
            try {
                val recordMonth = record.date.substring(3) // Získáme "MM.yyyy"
                Log.d("LoadRecordsForThisMonth", "Záznam datum: ${record.date}, extrahovaný měsíc: $recordMonth")
                recordMonth == monthStart
            } catch (e: Exception) {
                Log.e("LoadRecordsForThisMonth", "Chyba při filtrování: ${e.message}", e)
                false
            }
        }
    }

    //Výběr konkrétního data
    private fun showDatePickerDialog() {
        val calendar = Calendar.getInstance()

        val datePicker = DatePickerDialog(this, { _, year, month, day ->
            val dateFormat = SimpleDateFormat("dd.MM.yyyy", Locale.getDefault())
            dateFormat.timeZone = TimeZone.getTimeZone("Europe/Prague") // Nastavení časového pásma

            val selectedDate = dateFormat.format(Calendar.getInstance().apply {
                set(year, month, day)
            }.time)

            filterRecords { it.date == selectedDate }
        }, calendar.get(Calendar.YEAR), calendar.get(Calendar.MONTH), calendar.get(Calendar.DAY_OF_MONTH))

        datePicker.show()
    }

    //Výběr měsíce pro filtrování
    private fun showMonthPickerDialog() {
        val months = arrayOf(
            "Leden", "Únor", "Březen", "Duben", "Květen", "Červen",
            "Červenec", "Srpen", "Září", "Říjen", "Listopad", "Prosinec"
        )

        val builder = AlertDialog.Builder(this)
        builder.setTitle("Vyberte měsíc")
        builder.setItems(months) { _, which ->
            val selectedMonth = String.format("%02d", which + 1) // Převede na "01", "02", atd.
            val currentYear = Calendar.getInstance().get(Calendar.YEAR)
            val selectedMonthYear = "$selectedMonth.$currentYear"

            // Debugging
            Log.d("ShowMonthPickerDialog", "Vybraný měsíc: $selectedMonthYear")

            filterRecords { record ->
                try {
                    val recordMonth = record.date.substring(3) // Extrahuje "MM.yyyy"
                    Log.d("ShowMonthPickerDialog", "Záznam datum: ${record.date}, extrahovaný měsíc: $recordMonth")
                    recordMonth == selectedMonthYear
                } catch (e: Exception) {
                    Log.e("ShowMonthPickerDialog", "Chyba při filtrování: ${e.message}", e)
                    false
                }
            }
        }
        builder.show()
    }

    //Univerzální filtrovací metoda
    private fun filterRecords(predicate: (WorkRecord) -> Boolean) {
        val dateFormat = SimpleDateFormat("dd.MM.yyyy", Locale.getDefault())
        dateFormat.timeZone = TimeZone.getTimeZone("Europe/Prague") // Nastavení časového pásma

        db.collection("workRecords")
            .get()
            .addOnSuccessListener { result ->
                records.clear()
                for (document in result) {
                    try {
                        val dateString = document.getString("date") // Načteme datum jako String
                        if (dateString == null) {
                            Log.e("FilterRecords", "Chyba: datum nenalezeno u záznamu ${document.id}")
                            continue
                        }

                        val record = WorkRecord(
                            id = document.id,
                            activityName = document.getString("activityName") ?: "",
                            startTime = document.getString("startTime") ?: "",
                            endTime = document.getString("endTime") ?: "",
                            duration = calculateDuration(
                                document.getString("startTime") ?: "",
                                document.getString("endTime") ?: ""
                            ),
                            date = dateString, // Používáme naformátované datum
                            note = document.getString("note") ?: ""
                        )

                        if (predicate(record)) {
                            records.add(record)
                        }
                    } catch (e: Exception) {
                        Log.e("FilterRecords", "Chyba při zpracování záznamu: ${e.message}", e)
                    }
                }
                adapter.notifyDataSetChanged()
            }
            .addOnFailureListener { e ->
                Log.e("FilterRecords", "Chyba při načítání dat: ${e.message}", e)
                Toast.makeText(this, "Chyba při načítání dat.", Toast.LENGTH_LONG).show()
            }
    }

    //Výpočet délky trvání práce
    private fun calculateDuration(startTime: String, endTime: String): String {
        return try {
            val format = SimpleDateFormat("HH:mm", Locale.getDefault())
            val start = format.parse(startTime)
            val end = format.parse(endTime)
            if (start != null && end != null) {
                val diff = end.time - start.time
                val hours = diff / (1000 * 60 * 60)
                val minutes = (diff % (1000 * 60 * 60)) / (1000 * 60)
                String.format("%02d:%02d h", hours, minutes)
            } else {
                "N/A"
            }
        } catch (e: Exception) {
            "N/A"
        }
    }
}

```

# Editace výkazů

Vytvoříme si layout `activity_edit_record.xml` pro editaci výkazů, bode skoro stejný jako layout pro přidání výkazu, avšak zde s tlačítkem navíc pro smazání.

```
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:padding="16dp">

    <TextView
        android:id="@+id/tv_edit_record_title"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Upravit výkaz"
        android:textSize="20sp"
        android:textStyle="bold"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />

    <com.google.android.material.textfield.TextInputLayout
        android:id="@+id/til_activity_name"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="16dp"
        app:layout_constraintTop_toBottomOf="@id/tv_edit_record_title"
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
            android:hint="Začátek výkazu"
            android:background="@color/bcg_grey"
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
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="16dp"
        app:layout_constraintTop_toBottomOf="@id/til_start_time"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent">

        <com.google.android.material.textfield.TextInputEditText
            android:id="@+id/et_date"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="Datum"
            android:background="@color/bcg_grey" />
    </com.google.android.material.textfield.TextInputLayout>

    <com.google.android.material.textfield.TextInputLayout
        android:id="@+id/til_note"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="16dp"
        app:layout_constraintTop_toBottomOf="@id/til_date"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent">

        <com.google.android.material.textfield.TextInputEditText
            android:id="@+id/et_note"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:background="@color/bcg_grey"
            android:hint="Poznámka (volitelné)" />
    </com.google.android.material.textfield.TextInputLayout>

    <Button
        android:id="@+id/btn_save_changes"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Uložit změny"
        app:layout_constraintTop_toBottomOf="@id/til_note"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        android:layout_marginTop="24dp" />
    
    <Button
        android:id="@+id/btnDeleteRecord"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Smazat záznam"
        android:backgroundTint="@color/red"
        android:textColor="@android:color/white"
        android:layout_marginTop="16dp"
        app:layout_constraintTop_toBottomOf="@id/btn_save_changes"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"/>

    <Button
        android:id="@+id/btnHomepage"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginTop="176dp"
        android:text="Zpět"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.0"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@id/btnDeleteRecord" />
</androidx.constraintlayout.widget.ConstraintLayout>
```

Pro logiku editace si vytvoříme soubor `ActivityEditRecord`

Opět si zde nyní potřebujeme přidat metody, které nám umožní výběr data a času pomocí komponenty přímo pro to určené.

```
// Metoda pro výběr času
    private fun showTimePickerDialog(editText: TextInputEditText) {
        val calendar = Calendar.getInstance()
        val timePicker = TimePickerDialog(this, { _, hour, minute ->
            val formattedTime = String.format("%02d:%02d", hour, minute)
            editText.setText(formattedTime)
        }, calendar.get(Calendar.HOUR_OF_DAY), calendar.get(Calendar.MINUTE), true)
        timePicker.show()
    }

    // Metoda pro výběr data
    private fun showDatePickerDialog() {
        val calendar = Calendar.getInstance()
        val datePicker = DatePickerDialog(this, { _, year, month, day ->
            val formattedDate = String.format("%02d.%02d.%d", day, month + 1, year)
            binding.etDate.setText(formattedDate)
        }, calendar.get(Calendar.YEAR), calendar.get(Calendar.MONTH), calendar.get(Calendar.DAY_OF_MONTH))
        datePicker.show()
    }
```

Metoda `updateRecord` nám aktualizuje data ve výkaze

```
// Aktualizace záznamu
    private fun updateRecord() {
        val updatedActivityName = binding.etActivityName.text.toString()
        val updatedStartTime = binding.etStartTime.text.toString()
        val updatedEndTime = binding.etEndTime.text.toString()
        val updatedDate = binding.etDate.text.toString()
        val updatedNote = binding.etNote.text.toString()

        if (updatedActivityName.isEmpty() || updatedStartTime.isEmpty() || updatedEndTime.isEmpty() || updatedDate.isEmpty()) {
            Toast.makeText(this, "Vyplňte všechna povinná pole!", Toast.LENGTH_SHORT).show()
            return
        }

        recordId?.let { id ->
            val updatedRecord = mapOf(
                "activityName" to updatedActivityName,
                "startTime" to updatedStartTime,
                "endTime" to updatedEndTime,
                "date" to updatedDate,
                "note" to updatedNote
            )

            db.collection("workRecords").document(id)
                .update(updatedRecord)
                .addOnSuccessListener {
                    Toast.makeText(this, "Záznam byl úspěšně upraven!", Toast.LENGTH_LONG).show()
                    finish()
                }
                .addOnFailureListener { e ->
                    Toast.makeText(this, "Chyba při úpravě: ${e.message}", Toast.LENGTH_LONG).show()
                }
        }
    }
```

Pokud budeme chtít smazat náš záznam tak to nám umožní metoda `deleteRecord`

```
// Mazání záznamu
    private fun deleteRecord() {
        recordId?.let { id ->
            db.collection("workRecords").document(id)
                .delete()
                .addOnSuccessListener {
                    Toast.makeText(this, "Záznam byl úspěšně smazán!", Toast.LENGTH_LONG).show()
                    finish() // Ukončení aktivity po smazání
                }
                .addOnFailureListener { e ->
                    Toast.makeText(this, "Chyba při mazání: ${e.message}", Toast.LENGTH_LONG).show()
                }
        }
    }
```

Pro potvrzení smazání záznamu se nám pomocí funkce `showDeleteConfirmationDialog `

```
// Zobrazení dialogu pro potvrzení mazání
    private fun showDeleteConfirmationDialog() {
        AlertDialog.Builder(this)
            .setTitle("Smazat záznam")
            .setMessage("Opravdu chcete tento záznam smazat?")
            .setPositiveButton("Ano") { _, _ ->
                deleteRecord()
            }
            .setNegativeButton("Ne", null)
            .show()
    }
```

Aktualizaci celéh záznamu nám provede funkce `updateRecord`

```
// Aktualizace záznamu
    private fun updateRecord() {
        val updatedActivityName = binding.etActivityName.text.toString()
        val updatedStartTime = binding.etStartTime.text.toString()
        val updatedEndTime = binding.etEndTime.text.toString()
        val updatedDate = binding.etDate.text.toString()
        val updatedNote = binding.etNote.text.toString()

        if (updatedActivityName.isEmpty() || updatedStartTime.isEmpty() || updatedEndTime.isEmpty() || updatedDate.isEmpty()) {
            Toast.makeText(this, "Vyplňte všechna povinná pole!", Toast.LENGTH_SHORT).show()
            return
        }

        recordId?.let { id ->
            val updatedRecord = mapOf(
                "activityName" to updatedActivityName,
                "startTime" to updatedStartTime,
                "endTime" to updatedEndTime,
                "date" to updatedDate,
                "note" to updatedNote
            )

            db.collection("workRecords").document(id)
                .update(updatedRecord)
                .addOnSuccessListener {
                    Toast.makeText(this, "Záznam byl úspěšně upraven!", Toast.LENGTH_LONG).show()
                    finish()
                }
                .addOnFailureListener { e ->
                    Toast.makeText(this, "Chyba při úpravě: ${e.message}", Toast.LENGTH_LONG).show()
                }
        }
    }
```

Do metody `onCreate `si načteme data z Intentu

```
// Načtení dat z Intentu
        recordId = intent.getStringExtra("recordId")
        val activityName = intent.getStringExtra("activityName") ?: ""
        val startTime = intent.getStringExtra("startTime") ?: ""
        val endTime = intent.getStringExtra("endTime") ?: ""
        val date = intent.getStringExtra("date") ?: ""
        val note = intent.getStringExtra("note") ?: ""
```

Načtení dat výkazu do políček načteme dynamicky jednoduchým parametrem. Využíváme hodnoty, které jsme si definovali výše.

```
// Předvyplnění formuláře
        binding.etActivityName.setText(activityName)
        binding.etStartTime.setText(startTime)
        binding.etEndTime.setText(endTime)
        binding.etDate.setText(date)
        binding.etNote.setText(note)
```

## Podmínka mazání a úpravy záznamu

V aplikaci používáme podmínku, že záznamy není možné upravovat, mazat ani přidávat více jak 3 dny zpět a nemůžeme přidat výkaz na následující den. K tomu nám v aplikaci poslouží funkce `isOlderThanThreeDays`. To funkce zkoumá datum záznamu a porovnává ho z aktuálním datem. Na základě toho vyhodnotí zda je možné záznam přidat, upravit nebo smazat.

```
// Funkce pro kontrolu stáří záznamu
    private fun isOlderThanThreeDays(recordDate: String): Boolean {
        val sdf = SimpleDateFormat("dd.MM.yyyy", Locale.getDefault())
        val recordDateObj = sdf.parse(recordDate) ?: return true

        val threeDaysAgo = Calendar.getInstance().apply {
            add(Calendar.DAY_OF_YEAR, -3)
        }.time

        return recordDateObj.before(threeDaysAgo)
    }
```

Do metody `onCreate `přidáme podmínku, která nám zablokuje funční tlačítka pro úpravu a smazání záznamu, pokud je splněna podmínka funkce `isOlderThanThreeDays`

```
// Kontrola, zda je výkaz starší než 3 dny
        if (isOlderThanThreeDays(date)) {
            binding.btnSaveChanges.isEnabled = false
            binding.btnDeleteRecord.isEnabled = false
            Toast.makeText(this, "Tento záznam již nelze upravit ani smazat.", Toast.LENGTH_LONG).show()
        }
```

Celý kód pro soubor `ActivityEditRecord.kt`

```
package com.example.work_time_note

import android.app.AlertDialog
import android.app.DatePickerDialog
import android.app.TimePickerDialog
import android.content.Intent
import android.os.Bundle
import android.widget.Toast
import androidx.appcompat.app.AppCompatActivity
import com.example.work_time_note.databinding.ActivityEditRecordBinding
import com.google.android.material.textfield.TextInputEditText
import com.google.firebase.firestore.FirebaseFirestore
import java.text.SimpleDateFormat
import java.util.Calendar
import java.util.Locale

class ActivityEditRecord : AppCompatActivity() {

    private lateinit var binding: ActivityEditRecordBinding
    private val db = FirebaseFirestore.getInstance()
    private var recordId: String? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // SPRÁVNÝ binding soubor
        binding = ActivityEditRecordBinding.inflate(layoutInflater)
        setContentView(binding.root)

        // Načtení dat z Intentu
        recordId = intent.getStringExtra("recordId")
        val activityName = intent.getStringExtra("activityName") ?: ""
        val startTime = intent.getStringExtra("startTime") ?: ""
        val endTime = intent.getStringExtra("endTime") ?: ""
        val date = intent.getStringExtra("date") ?: ""
        val note = intent.getStringExtra("note") ?: ""

        // Předvyplnění formuláře
        binding.etActivityName.setText(activityName)
        binding.etStartTime.setText(startTime)
        binding.etEndTime.setText(endTime)
        binding.etDate.setText(date)
        binding.etNote.setText(note)

        // Přidání listenerů na výběr času a data
        binding.etStartTime.setOnClickListener { showTimePickerDialog(binding.etStartTime) }
        binding.etEndTime.setOnClickListener { showTimePickerDialog(binding.etEndTime) }
        binding.etDate.setOnClickListener { showDatePickerDialog() }

        // Kontrola, zda je výkaz starší než 3 dny
        if (isOlderThanThreeDays(date)) {
            binding.btnSaveChanges.isEnabled = false
            binding.btnDeleteRecord.isEnabled = false
            Toast.makeText(this, "Tento záznam již nelze upravit ani smazat.", Toast.LENGTH_LONG).show()
        }

        // Editace dat
        binding.btnSaveChanges.setOnClickListener {
            updateRecord()
        }

        // Mazání záznamu
        binding.btnDeleteRecord.setOnClickListener {
            showDeleteConfirmationDialog()
        }

        binding.btnHomepage.setOnClickListener {
            val intent = Intent(this, ActivityRecords::class.java)
            startActivity(intent)
        }
    }

    // Aktualizace záznamu
    private fun updateRecord() {
        val updatedActivityName = binding.etActivityName.text.toString()
        val updatedStartTime = binding.etStartTime.text.toString()
        val updatedEndTime = binding.etEndTime.text.toString()
        val updatedDate = binding.etDate.text.toString()
        val updatedNote = binding.etNote.text.toString()

        if (updatedActivityName.isEmpty() || updatedStartTime.isEmpty() || updatedEndTime.isEmpty() || updatedDate.isEmpty()) {
            Toast.makeText(this, "Vyplňte všechna povinná pole!", Toast.LENGTH_SHORT).show()
            return
        }

        recordId?.let { id ->
            val updatedRecord = mapOf(
                "activityName" to updatedActivityName,
                "startTime" to updatedStartTime,
                "endTime" to updatedEndTime,
                "date" to updatedDate,
                "note" to updatedNote
            )

            db.collection("workRecords").document(id)
                .update(updatedRecord)
                .addOnSuccessListener {
                    Toast.makeText(this, "Záznam byl úspěšně upraven!", Toast.LENGTH_LONG).show()
                    finish()
                }
                .addOnFailureListener { e ->
                    Toast.makeText(this, "Chyba při úpravě: ${e.message}", Toast.LENGTH_LONG).show()
                }
        }
    }

    // Zobrazení dialogu pro potvrzení mazání
    private fun showDeleteConfirmationDialog() {
        AlertDialog.Builder(this)
            .setTitle("Smazat záznam")
            .setMessage("Opravdu chcete tento záznam smazat?")
            .setPositiveButton("Ano") { _, _ ->
                deleteRecord()
            }
            .setNegativeButton("Ne", null)
            .show()
    }

    // Mazání záznamu
    private fun deleteRecord() {
        recordId?.let { id ->
            db.collection("workRecords").document(id)
                .delete()
                .addOnSuccessListener {
                    Toast.makeText(this, "Záznam byl úspěšně smazán!", Toast.LENGTH_LONG).show()
                    finish() // Ukončení aktivity po smazání
                }
                .addOnFailureListener { e ->
                    Toast.makeText(this, "Chyba při mazání: ${e.message}", Toast.LENGTH_LONG).show()
                }
        }
    }

    // Metoda pro výběr času
    private fun showTimePickerDialog(editText: TextInputEditText) {
        val calendar = Calendar.getInstance()
        val timePicker = TimePickerDialog(this, { _, hour, minute ->
            val formattedTime = String.format("%02d:%02d", hour, minute)
            editText.setText(formattedTime)
        }, calendar.get(Calendar.HOUR_OF_DAY), calendar.get(Calendar.MINUTE), true)
        timePicker.show()
    }

    // Metoda pro výběr data
    private fun showDatePickerDialog() {
        val calendar = Calendar.getInstance()
        val datePicker = DatePickerDialog(this, { _, year, month, day ->
            val formattedDate = String.format("%02d.%02d.%d", day, month + 1, year)
            binding.etDate.setText(formattedDate)
        }, calendar.get(Calendar.YEAR), calendar.get(Calendar.MONTH), calendar.get(Calendar.DAY_OF_MONTH))
        datePicker.show()
    }

    // Funkce pro kontrolu stáří záznamu
    private fun isOlderThanThreeDays(recordDate: String): Boolean {
        val sdf = SimpleDateFormat("dd.MM.yyyy", Locale.getDefault())
        val recordDateObj = sdf.parse(recordDate) ?: return true

        val threeDaysAgo = Calendar.getInstance().apply {
            add(Calendar.DAY_OF_YEAR, -3)
        }.time

        return recordDateObj.before(threeDaysAgo)
    }
}

```

# Budoucí možná implementace

* databáze uživatelů s přihlašováním
* přednastavení a omezení činností
* dynamická mzda na základě přednastavené činnosti

V případě dalších dotazů mě neváhejte kontaktovat na e-mail filip.vit@tul.cz