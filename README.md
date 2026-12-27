#include <stddef.h>

#define NB_CATEGORIES 6
#define CIP_LEN 10
#define NOM_MAX 64
#define LABO_MAX 64
#define STOCK_MAX 100000
#define PEREMPTION_MIN 200001
#define PEREMPTION_MAX 209912

typedef struct {
    char cip[CIP_LEN + 1];
    char nom[NOM_MAX];
    char labo[LABO_MAX];
    int peremption;
    int categorie;
    int stock;
    int seuil;
} Medicament;

extern const char *NOMS_CATEGORIES[NB_CATEGORIES];

int cip_cle(const char *neuf);
int cip_valide(const char *cip);
int medicament_valide(const Medicament *m, char *msg, size_t taille_msg);
int comparer_ci(const char *a, const char *b);
int cmp_nom(const void *a, const void *b);
int cmp_peremption(const void *a, const void *b);
int cmp_labo_nom(const void *a, const void *b);
void medicament_afficher(const Medicament *m);

#include <stdio.h>
#include <string.h>
#include <ctype.h>

/* Noms des six categories de medicaments */
const char *NOMS_CATEGORIES[NB_CATEGORIES] = {
    "Antalgiques",
    "Antibiotiques",
    "Antipaludiques",
    "Vitamines",
    "Anti-inflammatoires",
    "Autres"
};

/* 1. CALCUL DE LA CLE DE LUHN */
int cip_cle(const char *neuf)
{
    if (neuf == NULL || strlen(neuf) != 9)
        return -1;

    int somme = 0;

    for (int i = 8; i >= 0; i--)
    {
        if (neuf[i] < '0' || neuf[i] > '9')
            return -1;

        int chiffre = neuf[i] - '0';

        if ((8 - i) % 2 == 0)
        {
            chiffre = chiffre * 2;
            if (chiffre > 9)
                chiffre = chiffre - 9;
        }

        somme = somme + chiffre;
    }

    return (10 - somme % 10) % 10;
}

/* 2. VALIDATION DU CODE CIP */
int cip_valide(const char *cip)
{
    if (cip == NULL || strlen(cip) != CIP_LEN)
        return 0;

    for (int i = 0; i < CIP_LEN; i++)
    {
        if (cip[i] < '0' || cip[i] > '9')
            return 0;
    }

    char neuf[10];
    memcpy(neuf, cip, 9);
    neuf[9] = '\0';

    return cip_cle(neuf) == cip[9] - '0';
}

/* 3. MESSAGE D'ERREUR */
static int erreur(char *msg, size_t taille_msg, const char *texte)
{
    if (msg != NULL && taille_msg > 0)
        snprintf(msg, taille_msg, "%s", texte);

    return 0;
}

/* 4. VERIFICATION D'UNE CHAINE */
static int texte_valide(const char *texte, size_t taille)
{
    const char *fin = memchr(texte, '\0', taille);

    return fin != NULL && fin != texte;
}

/* 5. VALIDATION D'UN MEDICAMENT */
int medicament_valide(const Medicament *m, char *msg, size_t taille_msg)
{
    if (msg != NULL && taille_msg > 0)
        msg[0] = '\0';

    if (m == NULL)
        return erreur(msg, taille_msg, "Medicament absent");

    if (memchr(m->cip, '\0', sizeof m->cip) == NULL || !cip_valide(m->cip))
        return erreur(msg, taille_msg, "CIP invalide");

    if (!texte_valide(m->nom, sizeof m->nom))
        return erreur(msg, taille_msg, "Nom invalide");

    if (!texte_valide(m->labo, sizeof m->labo))
        return erreur(msg, taille_msg, "Laboratoire invalide");

    if (m->peremption < PEREMPTION_MIN ||
        m->peremption > PEREMPTION_MAX ||
        m->peremption % 100 < 1 ||
        m->peremption % 100 > 12)
        return erreur(msg, taille_msg, "Date de peremption invalide");

    if (m->categorie < 0 || m->categorie >= NB_CATEGORIES)
        return erreur(msg, taille_msg, "Categorie invalide");

    if (m->stock < 0 || m->stock > STOCK_MAX)
        return erreur(msg, taille_msg, "Stock hors limites");

    if (m->seuil < 0 || m->seuil > STOCK_MAX)
        return erreur(msg, taille_msg, "Seuil hors limites");

    return 1;
}

/* 6. COMPARAISON INSENSIBLE A LA CASSE */
int comparer_ci(const char *a, const char *b)
{
    while (*a != '\0' && *b != '\0')
    {
        int x = tolower((unsigned char)*a);
        int y = tolower((unsigned char)*b);

        if (x != y)
            return x - y;

        a++;
        b++;
    }

    return tolower((unsigned char)*a) - tolower((unsigned char)*b);
}

/* 7. COMPARAISON PAR NOM */
int cmp_nom(const void *a, const void *b)
{
    const Medicament *m1 = a;
    const Medicament *m2 = b;

    return comparer_ci(m1->nom, m2->nom);
}

/* 8. COMPARAISON PAR DATE DE PEREMPTION */
int cmp_peremption(const void *a, const void *b)
{
    const Medicament *m1 = a;
    const Medicament *m2 = b;

    if (m1->peremption < m2->peremption)
        return -1;

    if (m1->peremption > m2->peremption)
        return 1;

    return cmp_nom(a, b);
}

/* 9. COMPARAISON PAR LABORATOIRE ET NOM */
int cmp_labo_nom(const void *a, const void *b)
{
    const Medicament *m1 = a;
    const Medicament *m2 = b;

    int resultat = comparer_ci(m1->labo, m2->labo);

    if (resultat != 0)
        return resultat;

    return cmp_nom(a, b);
}

/* 10. AFFICHAGE D'UN MEDICAMENT */
void medicament_afficher(const Medicament *m)
{
    if (m == NULL || m->categorie < 0 || m->categorie >= NB_CATEGORIES)
        return;

    printf("%s | %s | %s | %04d-%02d | %s | stock %d (seuil %d)%s\n",
           m->cip,
           m->nom,
           m->labo,
           m->peremption / 100,
           m->peremption % 100,
           NOMS_CATEGORIES[m->categorie],
           m->stock,
           m->seuil,
           m->stock < m->seuil ? " !" : "");
}

/* 11. SAISIE AU CLAVIER */
static void lire(const char *invite, char *dest, size_t taille)
{
    printf("%s : ", invite);
    fflush(stdout);
    dest[0] = '\0';
    if (fgets(dest, (int)taille, stdin) == NULL)
        return;
    char *fin = strchr(dest, '\n');
    if (fin != NULL)
        *fin = '\0';
    else
    {
        int c;
        while ((c = getchar()) != '\n' && c != EOF)
            ;
    }
}

static int lire_entier(const char *invite)
{
    char ligne[32];
    int valeur;
    char reste;

    lire(invite, ligne, sizeof ligne);
    if (sscanf(ligne, "%d %c", &valeur, &reste) != 1)
        return -1;
    return valeur;
}

int main(void)
{
    Medicament m = {0};
    char msg[64];

    lire("CIP (10 chiffres)", m.cip, sizeof m.cip);
    lire("Nom", m.nom, sizeof m.nom);
    lire("Laboratoire", m.labo, sizeof m.labo);
    m.peremption = lire_entier("Peremption (AAAAMM)");
    printf("0=Antalgiques 1=Antibiotiques 2=Antipaludiques\n");
    printf("3=Vitamines 4=Anti-inflammatoires 5=Autres\n");
    m.categorie = lire_entier("Categorie");
    m.stock = lire_entier("Stock");
    m.seuil = lire_entier("Seuil");

    if (medicament_valide(&m, msg, sizeof msg))
        medicament_afficher(&m);
    else
        printf("Erreur : %s\n", msg);

    return 0;
}



