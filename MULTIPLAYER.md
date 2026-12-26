# Jogar com amigos

O Draft Rivals não tem servidor na nuvem. Uma pessoa **hospeda** (deixa o jogo aberto no computador dela) e os amigos entram pelo navegador. Cada pessoa usa o próprio perfil (nome + PIN), com as próprias moedas e coleção.

## Na mesma rede (Wi-Fi ou cabo)

1. Quem hospeda abre o jogo pelo atalho **Hospedar para amigos (Draft Rivals)**, ou liga no menu **Jogo → Hospedar para amigos**. A escolha fica salva.
2. O endereço para os amigos aparece na aba **Amigos**, no título da janela e em **Jogo → Endereço para os amigos** (com botão de copiar). Exemplo: `http://192.168.0.15:7777`.
3. Os amigos abrem esse endereço no navegador (PC ou celular), criam o próprio perfil e entram na sala com o código de 5 letras.

**Se o Windows perguntar sobre o firewall,** marque **Redes privadas** e permita. Se ninguém conseguir entrar:
- confira se a rede do Windows está como "Privada";
- em último caso, libere a porta 7777 no Firewall do Windows (Regra de entrada → Porta → TCP 7777 → apenas perfil Privado).

## Pela internet

Escolha **uma** destas opções. As duas primeiras não abrem nada no roteador e são as mais seguras.

### Tailscale (recomendado)
1. Todos instalam o [Tailscale](https://tailscale.com/) (gratuito para uso pessoal) e entram na mesma rede. Quem hospeda convida os amigos pelo painel.
2. Os amigos abrem `http://<IP-do-Tailscale-de-quem-hospeda>:7777`. O IP começa com `100.` e aparece no aplicativo do Tailscale.

### ZeroTier
1. Quem hospeda cria uma rede em [ZeroTier](https://www.zerotier.com/) e passa o ID da rede.
2. Os amigos entram na rede, e quem hospeda autoriza cada um no painel.
3. Os amigos usam o IP do ZeroTier de quem hospeda, com `:7777`.

### Redirecionamento de porta (só se souber o que está fazendo)
- No roteador, redirecione a porta TCP 7777 para o IP local do computador que hospeda e passe aos amigos o seu IP público.
- **Atenção:** isso expõe o jogo para a internet inteira. Qualquer um que achar o endereço consegue criar perfis no seu jogo.
- Feche o redirecionamento quando terminar de jogar.

## O que dá para jogar

- **Duelo de Draft (2 jogadores):** os dois montam o time com as mesmas opções, escolhem o plano em segredo e os times jogam uma partida. Empate vai para os pênaltis no futebol e para a prorrogação no basquete.
- **Draft por pontos (2 a 8 jogadores):** todos montam um time com as mesmas opções, e o ranking sai pelos pontos do time.
- **Fatal (2 jogadores):** cada um escolhe 7 cartas da própria coleção.
- **Trocas:** você propõe cartas e/ou moedas, o amigo aceita e você confirma. Enquanto a troca está aberta, as cartas ficam reservadas.

## Se a conexão cair

- A tela tenta voltar sozinha. Recarregar a página também funciona: a sala continua de onde parou.
- Se quem hospeda fechar o jogo, a sala volta quando ele abrir de novo.
- No Fatal, se o adversário ficar 60 segundos desconectado, você pode pedir a vitória por W.O.

**PIN:** use um que você não usa em mais nada. Depois de 5 erros seguidos, o perfil fica travado por alguns segundos, e a espera aumenta a cada nova série de erros.
