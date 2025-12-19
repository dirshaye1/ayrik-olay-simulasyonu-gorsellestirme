Bu depo, görselleştirmeye izin vermek için uygun günlük kaydı eklenmiş bir dizi ayrık olay simülasyon modeli örneği içerir.

Artık ilgili animasyon işlevlerine kendiniz erişmek için [vidigi](https://pypi.org/project/vidigi/) paketini yükleyebilirsiniz.

Vidigi hakkında daha fazla ayrıntı [deposunda](https://github.com/bergam0t/vidigi) veya [belgelerinde](https://bergam0t.github.io/vidigi/vidigi_docs/) bulunabilir.

---

# Giriş

Simpy'deki ayrık olay simülasyonlarının çıktılarının görsel olarak görüntülenmesi, simpy'nin sınırlamalarından biri olarak tanımlanmıştır ve bu durum, ticari modelleme tekliflerine veya JaamSim gibi GUI FOSS alternatiflerine kıyasla FOSS simülasyonunun benimsenmesini potansiyel olarak engellemektedir.

> Simul8 veya AnyLogic gibi sağlık araştırmalarında yaygın olarak kullanılan ticari DES yazılım paketleriyle karşılaştırıldığında, yaklaşımımızın bir sınırlaması, model tek bir replikasyon çalıştırırken güncellenen dinamik bir hasta yolu veya kuyruk ağı görüntülemememizdir. Buna Görsel Etkileşimli Simülasyon (VIS) denir ve kullanıcıların bir hasta yolunda süreç sorunlarının ve gecikmelerin nerede meydana geldiğini anlamalarına yardımcı olabilir; ancak tek replikasyonların aykırı değerler olabileceği uyarısıyla birlikte. Tarayıcı tabanlı bir uygulamayla uyumlu potansiyel bir FOSS çözümü, NetworkX gibi bir kuyruk ağını temsil edebilen bir Python paketi kullanabilir ve sonuçları matplotlib aracılığıyla görüntüleyebilir. Bir FOSS modeli için gelişmiş VIS gerekliyse, araştırmacıların web uygulamalarının dışına bakmaları gerekebilir; örneğin, salabim, DES modellerinin özel animasyonu için güçlü bir FOSS çözümü sunar.
> -  Monks T ve Harper A. Python ve web uygulamalarını kullanarak açık sağlık hizmeti sunumu simülasyon modellerinin kullanılabilirliğini iyileştirme [sürüm 2; hakem değerlendirmesi: 3 onaylandı]. NIHR Open Res 2023, 3:48 (https://doi.org/10.3310/nihropenres.13467.2)


Bu depo, aşağıdaki örnek gibi simpy modellerinden ayrık olay simülasyonlarının görsel olarak çekici, esnek görselleştirmelerinin oluşturulmasına izin veren kod içerir:

Nihai animasyonu oluşturmak için Plotly kullanılır, bu da kullanıcıların plotly grafiğini daha da özelleştirme veya genişletme yeteneğinden yararlanabileceği ve ayrıca Python için Streamlit, Dash veya Shiny gibi web çerçeveleriyle kolayca entegre olabileceği anlamına gelir.

Kod esnek olacak şekilde tasarlanmıştır ve çıktı olarak verilen günlüklerde gerekli tüm ayrıntıların sağlanması mümkünse ciw veya simmer gibi alternatif simülasyon paketleriyle potansiyel olarak kullanılabilir.

Konsepti geliştirmek ve göstermek için şimdiye kadar, başlangıçta bu tür bir görselleştirme düşünülerek tasarlanmamış birkaç mevcut simpy modeline görselleştirmeyi dahil etmek için kullanılmıştır:
- **bir küçük yaralanmalar birimi**, dallanan yollarla yüksek çözünürlüklerde modelin faydasını ve süreç adımlarını net bir şekilde belirlemek için özel bir arka plan ekleme yeteneğini gösterir

https://github.com/hsma-programme/Teaching_DES_Concepts_Streamlit/assets/29951987/1adc36a0-7bc0-4808-8d71-2d253a855b31

- **bir elektif cerrahi yolu** (iyileşme alanlarındaki yatakların kullanılamaması nedeniyle iptal edilen ameliyathane slotlarına odaklanarak), kalış süresinin yanı sıra ek metin ve grafik verileri görüntülenir

https://github.com/Bergam0t/simpy_visualisation/assets/29951987/12e5cf33-7ce3-4f76-b621-62ab49903113

- **bir toplum ruh sağlığı değerlendirme yolu**, randevu bekleme süresini göstermenin yanı sıra 'acil' hastaları farklı bir simgeyle vurgular ve randevuya katıldıklarında hasta simgelerinin altında sevkten randevuya kadar geçen süreyi gösterir.

https://github.com/Bergam0t/simpy_visualisation/assets/29951987/80467f76-90c2-43db-bf44-41ec8f4d3abd

- **kliniklerin havuzlandığı bir toplum ruh sağlığı değerlendirme yolu**, danışanlar için 'ev' kliniğini simge aracılığıyla göstererek 'ev' ve 'diğer' danışanlar arasındaki dengenin araştırılabilmesini sağlar.

https://github.com/Bergam0t/simpy_visualisation/assets/29951987/9f1378f3-1688-4fc1-8603-bd75cfc990fb

- **bir toplum ruh sağlığı değerlendirme ve tedavi yolu**, danışanların bir bekleme listesi, bir rezervasyon listesi arasında hareketini ve arada bir vaka yükünde otururken bir süre boyunca tekrar randevuları için geri dönmelerini gösterir.

https://github.com/Bergam0t/simpy_visualisation/assets/29951987/1cfe48cf-310d-4dc0-bfc2-3c2185e02f0f

# Mevcut bir modelden görselleştirme oluşturma

Görselleştirme koduyla çalışmak için mevcut modellerde iki temel şeyin gerçekleşmesi gerekir:
1. Tüm simpy kaynaklarının, bir ID özniteliğine sahip özel bir kaynak içeren simpy depolarına (stores) değiştirilmesi gerekir
2. Günlük kaydının kilit noktalara eklenmesi gerekir: **varış, (kuyruk, kaynak kullanımı başlangıcı, kaynak kullanımı bitişi), ayrılış**
burada ortadaki adımlar, gerektiği kadar çok kuyruk ve kaynak türü için tekrarlanabilir

## 1. Tüm simpy kaynaklarının, bir ID özniteliğine sahip özel bir kaynak içeren simpy depolarına değiştirilmesi gerekir

Kaynakların kullanımının doğru bir şekilde görselleştirilmesine izin vermek için - varlıkların kullandıkları süre boyunca aynı kaynakla kalmasıyla - bireysel kaynakları tanımlayabilmek ve izleyebilmek esastır.

Varsayılan olarak, bu Simpy kaynaklarıyla mümkün değildir. ID öznitelikleri veya benzerleri yoktur.

Mevcut modellere oldukça zahmetsizce düşen en kolay geçici çözüm, özel bir kaynak sınıfına sahip bir simpy deposu kullanmaktır.

Özel kaynak şu şekilde ayarlanır:

```{python}
class CustomResource(simpy.Resource):
    def __init__(self, env, capacity, id_attribute=None):
        super().__init__(env, capacity)
        self.id_attribute = id_attribute

    def request(self, *args, **kwargs):
        # Bir istek yapıldığında ID özniteliğini işlemek için mantık ekleyin
        return super().request(*args, **kwargs)

    def release(self, *args, **kwargs):
        # Bir serbest bırakma yapıldığında ID özniteliğini işlemek için mantık ekleyin
        return super().release(*args, **kwargs)
```

Simpy kaynaklarının oluşturulması daha sonra aşağıdaki desenle değiştirilir:
```{python}
beds = simpy.Store(environment)

for i in range(number_of_beds):
    beds.put(
        CustomResource(
            environment,
            capacity=1,
            id_attribute=i+1)
        )
```

Bir kaynağı standart şekilde talep etmek yerine, bunun yerine .get() yöntemini kullanırsınız.

```{python}
req = beds.get()
```
veya
```{python}
with beds.get() as req:
  ...KAYNAĞI KULLANAN KOD BURAYA...
```

Sonunda, 'with' notasyonunu kullanmış olsanız bile, kaynağı depoya geri koymak önemlidir, böylece bir sonraki talep edene sunulabilir:
```{python}
beds.put(req)
```
Bu, koşullu talep ile biraz daha karmaşık hale gelir (örneğin, bir kaynak talebinin yapıldığı ancak zamanında yerine getirilemezse talep edenin vazgeçtiği durumlarda). Bu, örnek 3'te gösterilmiştir.

Bunun yararı, günlük kaydı tutarken, kullanımda olan kaynağı kaydetmek için özel kaynağın `.id_attribute` özniteliğini kullanabilmemizdir.
Bunun, modelinizdeki bireysel kaynak kullanımını izlemek için daha geniş faydaları da olabilir.

## 2. Günlük kaydının kilit noktalara eklenmesi gerekir

Animasyon işlevine aşağıdaki düzene sahip bir olay günlüğü iletilmelidir:

| patient | pathway  | event_type        | event                    | time | resource_id |
|---------|----------|-------------------|--------------------------|------|-------------|
| 15      | Primary  | arrival_departure | arrival                  | 1.22 |             |
| 15      | Primary  | queue             | enter_queue_for_bed      | 1.35 |             |
| 27      | Revision | arrival_departure | arrival                  | 1.47 |             |
| 27      | Revision | queue             | enter_queue_for_bed      | 1.58 |             |
| 12      | Primary  | resource_use_end  | post_surgery_stay_ends   | 1.9  | 4           |
| 15      | Revision | resource_use      | post_survery_stay_begins | 1.9  | 4           |

Bunu başarmanın kolay bir yolu, süreçteki her önemli noktada bir listeye sözlükler eklemektir.
Örneğin:

```{python}
event_log = []
...
...
event_log.append(
      {'patient': id,
      'pathway': 'Revision',
      'event_type': 'resource_use',
      'event': 'post_surgery_stay_begins',
      'time': self.env.now,
      'resource_id': bed.id_attribute}
  )
```

Sözlükler listesi daha sonra şu kullanılarak bir pandas veri çerçevesine dönüştürülebilir:
```{python}
pd.DataFrame(event_log)
```
ve gerektiğinde animasyon işlevine iletilebilir.

### Olay türleri

Modelde dört olay türü desteklenir: 'arrival_departure', 'resource_use', 'resource_use_end' ve 'queue'.

Asgari olarak, 'arrival_departure' olaylarını ve şunlardan birini kullanmanız gerekecektir:
- 'resource_use'/'resource_use_end'
- VEYA 'queue'

Ayrıca aynı model içinde hem 'resource_use' hem de 'queue'yu çok etkili bir şekilde kullanabilirsiniz (bkz. `ex_1_simplest_case`, `ex_2_branching_and_optional_paths` ve `ex_3_theatres_beds`).

#### arrival_departure

Bunun içinde, varlık başına en az iki 'arrival_departure' olayı zorunludur - aşağıda gösterildiği gibi her ikisi de `arrival_departure` olay türüne sahip `arrival` ve `depart`.

```{python}
event_log.append(
      {'patient': unique_entity_identifier,
      'pathway': 'Revision',
      'event_type': 'arrival_departure',
      'event': 'arrival',
      'time': env.now}
  )
```

```{python}
event_log.append(
      {'patient': unique_entity_identifier,
      'pathway': 'Revision',
      'event_type': 'arrival_departure',
      'event': 'depart',
      'time': env.now}
  )
```
Bunlar kritiktir çünkü hastaların modelde ilk ve son ne zaman görüneceğini belirlemek için kullanılırlar.
Tüm hasta türleri için bir ayrılış adımı eklemeyi unutmak, bireysel anlar için olay günlüklerinin boyutu süresiz olarak artmaya devam edeceğinden yavaş model performansına yol açabilir.

### queue (kuyruk)

Kuyruklar modeldeki kilit adımlardır.

`ex_4_community` ve `ex_5_community_follow_up`, bir simpy kaynağının kullanıldığı bir adım olmayan, bunun yerine varlıklar için aşamalar arasında geçecek süreyi belirleyen bir rezervasyon takvimi kullanan model örnekleridir.

Süreçteki her önemli adımı bir 'queue' adımı olarak izleyerek, hastaların hareketi doğru bir şekilde izlenebilir.

Hastalar, kuyruğa eklendikleri noktaya göre sıralanacak ve ilk girişler kuyruğun önünde (sağ alt) görünecektir.

```{python}
event_log.append(
            {'patient': unique_entity_identifier,
             'pathway': 'High intensity',
             'event_type': 'queue',
             'event': 'appointment_booked_waiting',
             'time': self.env.now
             }
        )
```

Yukarıda gösterilen anahtarlar zorunlu olsa da, bir adımın günlüğüne istediğiniz kadar ek anahtar ekleyebilirsiniz. Bu, olay günlüğünü animasyonun yanı sıra başka amaçlar için de esnek bir şekilde kullanmanıza olanak tanır.

### resource_use ve resource_use_end

Kaynak kullanımını dahil etmek daha karmaşıktır ancak kuyruğa göre iki temel faydası vardır:
- kullanıcılar kaynak kullanımı aşamasından 'geçmeyeceği' için (bu, daha az deneyimli izleyiciler için de kafa karıştırıcı olabilir) bir kaynağın tek bir varlık tarafından kullanımda olduğu süreyi izlemek daha kolay hale gelir
- mevcut olan toplam kaynak sayısını göstermek mümkün hale gelir, bu da kaynakların farklı aşamalarda ne kadar iyi kullanıldığını anlamayı kolaylaştırır

```{python}
class CustomResource(simpy.Resource):
    def __init__(self, env, capacity, id_attribute=None):
        super().__init__(env, capacity)
        self.id_attribute = id_attribute

    def request(self, *args, **kwargs):
        # Bir istek yapıldığında ID özniteliğini işlemek için mantık ekleyin
        # Örneğin, talep edene bir ID atayabilirsiniz
        # self.id_attribute = assign_id_logic()
        return super().request(*args, **kwargs)

    def release(self, *args, **kwargs):
        # Bir serbest bırakma yapıldığında ID özniteliğini işlemek için mantık ekleyin
        # Örneğin, ID özniteliğini sıfırlayabilirsiniz
        # reset_id_logic(self.id_attribute)
        return super().release(*args, **kwargs)

triage = simpy.Store(self.env)

for i in range(n_triage):
    triage.put(
        CustomResource(
            env,
            capacity=1,
            id_attribute = i+1)
        )

# oturum açma/triyaj isteği
triage_resource = yield triage.get()

event_log.append(
    {'patient': unique_entity_identifier,
     'pathway': 'Trauma',
     'event_type': 'resource_use',
     'event': 'triage_begins',
     'time': env.now,
     'resource_id': triage_resource.id_attribute
    }
)

yield self.env.timeout(1)

event_log.append(
            {'patient': unique_entity_identifier,
             'pathway': 'Trauma',
             'event_type': 'resource_use_end',
             'event': 'triage_complete',
             'time': env.now,
             'resource_id': triage_resource.id_attribute}
        )

# Kaynak artık kullanımda değil, bu yüzden depoya geri koyun
triage.put(triage_resource)
```
Olay konumu ayrıntılarınızı sağlarken, sadece kaynak için bir tanımlayıcı eklemeniz gerekir.

NOT: Şu anda bu, kaynaklarınızı yönetmek için bir nesne kullanmanızı gerektirir. Bu gereksinimin çalışmanın gelecekteki bir sürümünde kaldırılması ve daha fazla esneklik sağlanması planlanmaktadır.

```{python}
{'event': 'TRAUMA_stabilisation_begins',
 'x': 300, 'y': 500, 'resource':'n_trauma', 'label': "Stabilize<br>Ediliyor" }
```

# Animasyonu oluşturma

## Animasyonda olay konumlandırmasını belirleme
Olay günlüğü oluşturulduktan sonra, her kuyruğun ve kaynağın konumları ayarlanmalıdır.

Bunu oluşturmanın kolay bir yolu, `pd.DataFrame` işlevine bir sözlük listesi iletmektir.

Gerekli sütunlar şunlardır:
`event`: Bu, olay günlüğündeki olay için kullanılan etiketle eşleşmelidir
`x`: Animasyon için olayın x koordinatı. Bu, bir kuyruğun sağ alt köşesine veya kaynakların orta noktasına karşılık gelecektir.
`y`: Animasyon için olayın y koordinatı. Bu, bir kuyruğun en alt satırına veya kaynakların merkezi noktasına karşılık gelecektir.
`label`: Aşama için bir etiket. Etiketleri yerleşik olan bir arka plan resmi kullanmayı seçerseniz bu daha sonraki bir adımda gizlenebilir. Etiketteki satır sonlarının `<br>` HTML etiketi kullanılarak oluşturulabileceğini unutmayın.
`resource` (İSTEĞE BAĞLI): Yalnızca adım bir resource_use adımıysa gereklidir. Bu, `animate_activity_log()` işlevine iletilen 'senaryo' nesnesine bakar ve o adım için mevcut kaynak sayısını vermesi gereken verilen ada sahip özniteliği çeker.

```{python}
        event_position_df = pd.DataFrame([
                # Triyaj
                {'event': 'triage_wait_begins',
                 'x':  160, 'y': 400, 'label': "Triyaj<br>Bekleniyor"  },
                {'event': 'triage_begins',
                 'x':  160, 'y': 315, 'resource':'n_triage', 'label': "Triyaj Yapılıyor" },

                # Travma yolu
                {'event': 'TRAUMA_stabilisation_wait_begins',
                 'x': 300, 'y': 560, 'label': "Stabilizasyon<br>Bekleniyor" },
                {'event': 'TRAUMA_stabilisation_begins',
                 'x': 300, 'y': 500, 'resource':'n_trauma', 'label': "Stabilize<br>Ediliyor" },

                {'event': 'TRAUMA_treatment_wait_begins',
                 'x': 630, 'y': 560, 'label': "Tedavi<br>Bekleniyor" },
                {'event': 'TRAUMA_treatment_begins',
                 'x': 630, 'y': 500, 'resource':'n_cubicles', 'label': "Tedavi<br>Ediliyor" },

                 {'event': 'exit',
                 'x':  670, 'y': 330, 'label': "Çıkış"}
            ])
```

## Animasyonu oluşturma
Animasyonu oluşturmanın iki ana yolu vardır:
- tek adımlı `animate_activity_log()` işlevini kullanma (bunun örnekleri için pages/1_Simple_ED_interactive, pages/2_Simple_ED_Forced_Overcrowding veya pages/3_Complex_ED_Interactive sayfalarına bakın)
- `reshape_for_animations()`, `generate_animation_df()` ve `generate_animation()` işlevlerini ayrı ayrı kullanma, her birinin çıktısını bir sonraki adıma iletme (bunun örnekleri ve bu yaklaşımla sunabileceğiniz ekstra özelleştirme hakkında fikir edinmek için pages/4_HEP_Orthopaedic_Surgery, pages/5_Community_Booking_Model veya pages/6_Community_Booking_Model_Multistep sayfalarına bakın)

# Örnek olarak kullanılan modeller

## Acil servis (Tedavi Merkezi) modeli
Monks.T, Harper.A, Anagnoustou. A, Allen.M, Taylor.S. (2022) Open Science for Computer Simulation

https://github.com/TomMonks/treatment-centre-sim

Acil servis modeli için düzen kodu: https://github.com/hsma-programme/Teaching_DES_Concepts_Streamlit

## Hastane verimlilik projesi modeli
Harper, A., & Monks, T. Hospital Efficiency Project Orthopaedic Planning Model Discrete-Event Simulation [Computer software]. https://doi.org/10.5281/zenodo.7951080

https://github.com/AliHarp/HEP/tree/main

## Zamanlama örneği ile simülasyon modeli
Monks, T.

https://github.com/health-data-science-OR/stochastic_systems

https://github.com/health-data-science-OR/stochastic_systems/tree/master/labs/simulation/lab5
