# DevOps Internship Challenge - Karlo Mikec

## Struktura projekta

```
.
├── Dockerfile                 # Custom nginx image
├── index.html                 # Web stranica s mojim imenom
├── kubernetes/
│   ├── deployment.yaml        # K8s Deployment (2 replike)
│   ├── service.yaml           # ClusterIP Service
│   └── ingress.yaml           # Traefik Ingress
├── terraform/
│   ├── vm/                    # IaC za Azure VM
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   └── aks/                   # IaC za AKS klaster
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
└── README.md
```

---

## Part 1 - Virtual Machine i Docker

### 1. Azure for Students - pristup cloud platformi

**Sto**: Aktivirao sam Azure for Students preko FOI email racuna (`kmikec20@foi.hr`).

**Zasto**: Azure for Students daje $100 besplatnog kredita bez potrebe za kreditnom karticom. To je dovoljno za pokretanje VM-a i AKS klastera za ovaj projekt.

**Koraci**:
1. Prijava na [GitHub Student Developer Pack](https://education.github.com/pack) s fakultetskim emailom
2. Aktivacija [Azure for Students](https://azure.microsoft.com/en-us/free/students/) — verificirao studentski status
3. Dobio $100 kredita s rokom trajanja od 365 dana

---

### 2. Kreiranje Linux VM-a

**Sto**: Kreirao sam Ubuntu 22.04 LTS virtualnu masinu na Azureu s dodatnim data diskom od 32 GB.

**Zasto**: VM je potreban kao okruzenje za pokretanje Docker kontejnera. Dodatni disk od 32 GB sluzi za Docker podatke — odvajamo ih od sistemskog diska kako bi se izbjeglo da Docker kontejneri i slike ispune sistemski disk i sruše VM.

**Problem 1 — ogranicenje regija**: Azure for Students ima policy koji dozvoljava kreiranje resursa samo u odredenim regijama. Pokusao sam `westeurope` i `eastus`, ali oboje su bili blokirani.

Otkrio sam dozvoljene regije ovom komandom:
```bash
az policy assignment list --query "[?displayName=='Allowed resource deployment regions'].parameters.listOfAllowedLocations.value" -o json
```
Rezultat: `polandcentral`, `uaenorth`, `italynorth`, `spaincentral`, `germanywestcentral`

**Problem 2 — nedostupni VM tipovi**: `Standard_B1s` (najjeftiniji) nije bio dostupan ni u jednoj dozvoljenoj regiji. Provjerio sam dostupne tipove:
```bash
az vm list-skus --location polandcentral --resource-type virtualMachines --size Standard_B -o table
```
Odabrao sam `Standard_B2als_v2` kao najmanji dostupni tip.

**Komande koje sam koristio**:
```bash
# 1. Prijava na Azure CLI
az login

# 2. Kreiranje resource grupe (logicko grupiranje svih resursa)
az group create --name rg-devops-project --location polandcentral

# 3. Kreiranje VM-a s SSH kljucem i data diskom
az vm create \
  --resource-group rg-devops-project \
  --name vm-devops \
  --image Canonical:0001-com-ubuntu-server-jammy:22_04-lts:latest \
  --size Standard_B2als_v2 \
  --admin-username devops \
  --ssh-key-values ~/.ssh/id_rsa.pub \
  --authentication-type ssh \
  --public-ip-sku Standard \
  --data-disk-sizes-gb 32

# 4. Otvaranje porta 80 za HTTP promet
az vm open-port --resource-group rg-devops-project --name vm-devops --port 80 --priority 1002
```

**Rezultat**: VM pokrenut na IP adresi `20.215.211.138`.

---

### 3. SSH kljuc i gasenje password logina

**Sto**: Generirao sam SSH kljuc, spojio se na VM, i ugasio mogucnost prijave lozinkom.

**Zasto**: SSH kljucevi su sigurniji od lozinki jer koriste asimetricnu kriptografiju (privatni/javni kljuc). Gasenje password logina sprecava brute-force napade na VM — napadac ne moze pogadati lozinke jer taj mehanizam vise ne postoji.

**Komande**:
```bash
# Na lokalnom racunalu — generiranje SSH kljuca (4096-bit RSA)
ssh-keygen -t rsa -b 4096 -C "kmikec20@foi.hr"

# Spajanje na VM
ssh devops@20.215.211.138

# Na VM-u — gasenje password autentifikacije
sudo sed -i 's/^#*PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo sed -i 's/^#*KbdInteractiveAuthentication.*/KbdInteractiveAuthentication no/' /etc/ssh/sshd_config

# Ponovno ucitavanje SSH konfiguracije (reload, ne restart — sigurnije jer ne prekida aktivnu sesiju)
sudo systemctl reload sshd
```

**Vazno**: Uvijek provjeriti da SSH kljuc radi PRIJE nego se ugasi password login — inace se mozemo zakljucati iz VM-a.

---

### 4. Montiranje data diska i instalacija Dockera

**Sto**: Formatirao sam 32 GB data disk, montirao ga na `/mnt/docker-data`, instalirao Docker, i konfigurirao ga da sprema podatke na taj disk.

**Zasto**: Docker po defaultu sprema slike, kontejnere i volumene u `/var/lib/docker` na sistemskom disku. Ako se sistemski disk napuni, VM postaje neupotrebljiv. Odvojeni disk osigurava da Docker podaci ne utjecu na rad sustava.

**Komande**:
```bash
# Pronalazenje data diska (32 GB disk je /dev/sdb)
lsblk

# Formatiranje diska u ext4 filesystem
sudo mkfs.ext4 /dev/sdb

# Kreiranje mount pointa i montiranje
sudo mkdir -p /mnt/docker-data
sudo mount /dev/sdb /mnt/docker-data

# Dodavanje u /etc/fstab za automatsko montiranje pri rebootu
echo '/dev/sdb /mnt/docker-data ext4 defaults 0 2' | sudo tee -a /etc/fstab
```

**Instalacija Dockera**:
```bash
# Dodavanje Docker GPG kljuca i repozitorija
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo $VERSION_CODENAME) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Instalacija Docker enginea
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin

# Dodavanje korisnika u docker grupu (da ne treba sudo za svaku komandu)
sudo usermod -aG docker devops
```

**Konfiguracija Dockera za koristenje data diska**:
```bash
# Postavljanje data-root na montirani disk
sudo tee /etc/docker/daemon.json <<EOF
{
  "data-root": "/mnt/docker-data"
}
EOF

sudo systemctl restart docker

# Verifikacija
docker info | grep "Docker Root Dir"
# Output: Docker Root Dir: /mnt/docker-data
```

---

### 5. Build custom Nginx imagea

**Sto**: Napisao sam `Dockerfile` koji gradi custom nginx image s HTML stranicom koja prikazuje moje ime.

**Zasto**: Zadatak zahtijeva da se kreira vlastiti Docker image. Koristim `nginx:alpine` kao base image jer je najmanji (~7 MB) i sadrzi sve sto je potrebno za serviranje statickog sadrzaja.

**Dockerfile**:
```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

- `FROM nginx:alpine` — koristimo Alpine varijantu jer je najlaksa
- `COPY index.html` — kopiramo nasu HTML stranicu na defaultnu nginx lokaciju
- `EXPOSE 80` — dokumentiramo da kontejner slusa na portu 80
- `CMD` — pokrecemo nginx u foreground modu (potrebno za Docker)

**Problem — multi-arch build**: Buildao sam image na Apple Silicon Macu (ARM arhitektura), ali Azure VM koristi x86_64 (amd64). Obican `docker build` kreira image samo za trenutnu arhitekturu.

**Rjesenje**: Koristio sam `docker buildx` za cross-platform build:
```bash
# Build za linux/amd64 i odmah push na Docker Hub
docker buildx build --platform linux/amd64 -t karlomikec/nginx-devops:latest --push .
```

---

### 6. Push na Docker Hub

**Sto**: Pushao sam image na Docker Hub pod accountom `karlomikec`.

**Zasto**: Docker Hub je javni registar Docker slika. Pushanjem imagea na Docker Hub, mozemo ga pullati s bilo kojeg racunala ili servera — ukljucujuci nas Azure VM i AKS klaster.

**Komande**:
```bash
# Prijava na Docker Hub
docker login

# Build za ispravnu arhitekturu i push
docker buildx build --platform linux/amd64 -t karlomikec/nginx-devops:latest --push .
```

Image dostupan na: `docker.io/karlomikec/nginx-devops:latest`

---

### 7. Pokretanje na VM-u

**Sto**: Pullao sam image s Docker Huba na VM i pokrenuo kontejner na portu 80.

**Zasto**: Ovo dokazuje da se image moze koristiti na bilo kojem stroju — ne samo na mom lokalom racunalu. Korisnik moze pristupiti stranici putem javne IP adrese VM-a.

**Komande (na VM-u)**:
```bash
# Pull imagea s Docker Huba
sudo docker pull karlomikec/nginx-devops:latest

# Pokretanje kontejnera
sudo docker run -d -p 80:80 --restart unless-stopped --name nginx-karlo karlomikec/nginx-devops:latest
```

- `-d` — pokreni u pozadini (detached mode)
- `-p 80:80` — mapiraj port 80 hosta na port 80 kontejnera
- `--restart unless-stopped` — automatski restartaj kontejner ako padne ili se VM restartira
- `--name nginx-karlo` — daj kontejneru citljivo ime

**Rezultat**: Stranica dostupna na `http://20.215.211.138`

---

## Part 2 - Kubernetes (AKS)

### 8. Kreiranje AKS klastera

**Sto**: Kreirao sam Azure Kubernetes Service klaster s jednim nodom.

**Zasto**: Kubernetes omogucava orkestraciju kontejnera — automatsko skaliranje, self-healing (ako kontejner padne, K8s ga restartira), rolling updates, i load balancing. AKS je managed Kubernetes — Azure upravlja control planeom, mi samo definiramo sto zelimo pokrenuti.

**Problem — provider registracija**: Azure for Students subskripcija nema automatski registriran `Microsoft.ContainerService` provider (potreban za AKS).

**Rjesenje**:
```bash
# Registracija providera (jednokratno)
az provider register --namespace Microsoft.ContainerService

# Provjera statusa (treba oko 2 minute)
az provider show -n Microsoft.ContainerService --query "registrationState" -o tsv
# Cekamo dok ne pokaze: "Registered"
```

**Komande**:
```bash
# Kreiranje resource grupe za AKS
az group create --name rg-devops-aks --location polandcentral

# Kreiranje AKS klastera (1 node za ustedu kredita)
az aks create \
  --resource-group rg-devops-aks \
  --name aks-devops-challenge \
  --node-count 1 \
  --node-vm-size Standard_B2als_v2 \
  --generate-ssh-keys

# Dohvat kubeconfig-a (povezuje kubectl s klasterom)
az aks get-credentials --resource-group rg-devops-aks --name aks-devops-challenge

# Verifikacija
kubectl get nodes
```

---

### 9. Deploy Nginx imagea na Kubernetes

**Sto**: Deploirao sam `karlomikec/nginx-devops:latest` image na AKS klaster koristeci Kubernetes manifeste.

**Zasto**: Umjesto rucnog pokretanja kontejnera (`docker run`), Kubernetes koristi deklarativne YAML manifeste. Mi opisemo *zeljeno stanje* (npr. "zelim 2 replike nginx-a"), a Kubernetes se brine da to stanje bude zadovoljeno.

**deployment.yaml** — definira *sto* pokrenuti:
- 2 replike (podova) za visoku dostupnost
- Resource limiti za sprjecavanje prekomjerne potrosnje resursa
- Image: `karlomikec/nginx-devops:latest`

**service.yaml** — definira *kako* pristupiti podovima:
- Tip `ClusterIP` — interni pristup unutar klastera
- Mapira port 80 na kontejner port 80
- Kubernetes automatski load-balancira izmedu replika

**Komande**:
```bash
kubectl apply -f kubernetes/deployment.yaml
kubectl apply -f kubernetes/service.yaml

# Provjera da podovi rade
kubectl get pods
kubectl get svc
```

---

### 10. Traefik Ingress Controller

**Sto**: Instalirao sam Traefik kao ingress controller i konfigurirao ingress pravila za usmjeravanje HTTP prometa na nginx servis.

**Zasto**: Kubernetes `ClusterIP` servis je dostupan samo unutar klastera. Potreban nam je nacin da izlozimo servis prema internetu. Ingress controller (Traefik) prima vanjski promet i usmjerava ga na ispravni interni servis prema definiranim pravilima.

**Problem — Traefik port binding**: Traefik v3 trci kao non-root korisnik i ne moze direktno bindati port 80 (privilegirani port). Pod je padao u `CrashLoopBackOff` s greskom `listen tcp :80: bind: permission denied`.

**Rjesenje**: Konfigurirati Traefik da interno slusa na visim portovima (8000, 8443), dok LoadBalancer servis mapira vanjske portove (80, 443) na te interne portove.

**Instalacija Traefika putem Helma**:
```bash
# Helm je package manager za Kubernetes (kao apt za Ubuntu)
helm repo add traefik https://traefik.github.io/charts
helm repo update

# Instalacija s ispravnom port konfiguracijom
helm install traefik traefik/traefik \
  --set service.type=LoadBalancer \
  --set ports.web.port=8000 \
  --set ports.web.exposedPort=80 \
  --set ports.websecure.port=8443 \
  --set ports.websecure.exposedPort=443

# Cekanje da LoadBalancer dobije vanjsku IP adresu
kubectl get svc traefik --watch
```

**ingress.yaml** — definira pravila usmjeravanja:
- `ingressClassName: traefik` — koristi Traefik kao ingress controller
- Sav HTTP promet na `/` usmjeri na servis `nginx-karlo` na portu 80

**Komande**:
```bash
kubectl apply -f kubernetes/ingress.yaml

# Dohvat vanjske IP adrese
kubectl get svc traefik -o jsonpath='{.status.loadBalancer.ingress[0].ip}'
```

**Rezultat**: Stranica dostupna na `http://20.215.91.31`

---

## Tok prometa (od korisnika do kontejnera)

```
Korisnikov browser
    ↓ HTTP zahtjev na http://20.215.91.31
Azure Load Balancer (javna IP adresa, port 80)
    ↓ prosljeduje na port 8000
Traefik Pod (Ingress Controller)
    ↓ cita Ingress pravila, usmjerava na servis
Kubernetes Service (nginx-karlo, ClusterIP)
    ↓ load-balancira izmedu replika
Nginx Pod 1 ili Pod 2 (kontejner s HTML stranicom)
    ↓ vraca HTML
Korisnikov browser prikazuje "Karlo Mikec"
```

---

## Kljucni koncepti

### Sto je Ingress Controller?
Komponenta unutar Kubernetesa koja nadzire Ingress resurse i konfigurira reverse proxy (npr. Traefik, Nginx) za usmjeravanje vanjskog HTTP prometa na ispravne interne servise. Bez ingress controllera, Ingress resursi su samo deklaracije bez efekta.

### Sto radi Traefik?
Traefik je nas ingress controller. On:
- Slusa na vanjskoj IP adresi (kroz LoadBalancer servis)
- Automatski otkriva nove Ingress resurse putem Kubernetes API-ja
- Usmjerava zahtjeve na odgovarajuce backend servise
- Podrzava automatsku konfiguraciju bez restarta

### Sto je Load Balancing?
Distribucija dolaznog mreznog prometa na vise servera (ili podova) kako nijedan ne bi bio preopterecen. U nasem projektu postoje dva nivoa:
- **Azure Load Balancer**: distribuira promet na AKS nodove
- **Kubernetes Service**: distribuira promet na pod replike (2 replike u nasem deploymentu)

### ClusterIP vs NodePort vs LoadBalancer

| Tip | Pristup | Kad koristiti |
|-----|---------|---------------|
| **ClusterIP** | Samo unutar klastera | Default. Za komunikaciju medu servisima |
| **NodePort** | Izvana preko `<NodeIP>:<port>` (30000-32767) | Jednostavan vanjski pristup, nije za produkciju |
| **LoadBalancer** | Izvana preko cloud load balancera | Produkcija. Dobije javnu IP adresu od Azurea |

U ovom projektu: nginx servis koristi **ClusterIP** (interni), a **Traefik** koristi **LoadBalancer** (javna IP). Traefik usmjerava promet na interni ClusterIP servis.

---

## Bonus - Terraform (Infrastructure as Code)

Terraform konfiguracije se nalaze u `terraform/` direktoriju. Omogucavaju automatsko kreiranje infrastrukture jednom komandom umjesto rucnog klikanja po Azure portalu.

```bash
# VM infrastruktura
cd terraform/vm
terraform init    # inicijalizacija providera
terraform plan    # pregled promjena koje ce se napraviti
terraform apply   # primjena promjena

# AKS infrastruktura
cd terraform/aks
terraform init
terraform plan
terraform apply
```

---

## Problemi na koje sam naisao i kako sam ih rijesio

| Problem | Uzrok | Rjesenje |
|---------|-------|---------|
| `RequestDisallowedByAzure` pri kreiranju VM-a | Azure for Students dopusta samo 5 regija | Provjerio dozvoljene regije kroz `az policy assignment list` i koristio `polandcentral` |
| `SkuNotAvailable` za `Standard_B1s` | Taj VM tip nije dostupan u dozvoljenim regijama | Provjerio dostupne tipove s `az vm list-skus` i koristio `Standard_B2als_v2` |
| Docker image ne radi na VM-u (`no matching manifest for linux/amd64`) | Build na Apple Silicon Macu kreira ARM image, a VM je x86_64 | Koristio `docker buildx build --platform linux/amd64` za cross-platform build |
| `MissingSubscriptionRegistration` za AKS | `Microsoft.ContainerService` provider nije registriran na studentskoj subskripciji | Registrirao s `az provider register --namespace Microsoft.ContainerService` |
| Traefik pod pada u `CrashLoopBackOff` | Traefik v3 trci kao non-root i ne moze bindati port 80 | Konfigurirao interne portove 8000/8443 mapirane na vanjske 80/443 |

---

## Koristeni alati

| Alat | Verzija | Svrha |
|------|---------|-------|
| Azure CLI | 2.84.0 | Upravljanje Azure resursima iz terminala |
| Docker | 29.3.1 | Buildanje i pokretanje kontejnera |
| kubectl | - | Upravljanje Kubernetes klasterom |
| Helm | - | Instalacija Traefika kao Kubernetes paketa |
| Terraform | - | Infrastructure as Code (bonus) |

---

## Cleanup

Za izbjegavanje nepotrebnih troskova:
```bash
# Brisanje AKS resursa
az group delete --name rg-devops-aks --yes --no-wait

# Brisanje VM resursa
az group delete --name rg-devops-project --yes --no-wait
```
