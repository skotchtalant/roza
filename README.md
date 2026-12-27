import numpy as np, subprocess, random, os, re, inspect, matplotlib
from PIL import Image, ImageDraw, ImageFont, ImageFilter, ImageChops
# Здесь можно менять надписи
TEXT1='для тебя:'
TEXT2='моя любимая'

W,H,FPS,N=720,1280,30,270
S=2
F=os.path.join(matplotlib.get_data_path(),'fonts','ttf')+os.sep
mono=ImageFont.truetype(F+'DejaVuSansMono-Bold.ttf',11)
f1=ImageFont.truetype(F+'DejaVuSans.ttf',44)
f2=ImageFont.truetype(F+'DejaVuSerif-Italic.ttf',60)
def ss(x): x=np.clip(x,0,1); return x*x*(3-2*x)
# background
yy,xx=np.mgrid[0:H,0:W]
d=np.clip(np.hypot(xx-W/2,yy-H*0.57)/700,0,1)[...,None]
BG=Image.fromarray((np.array([78,22,50])*(1-d)+np.array([28,18,30])*d).astype(np.uint8))
# text texture
tm=Image.new('L',(W,H),0); td=ImageDraw.Draw(tm)
for i,y in enumerate(range(0,H,11)):
    td.text((-(i*23%60),y),'для•тебя•'*14,font=mono,fill=255)
tex=(np.array(tm,np.float32)/255)[...,None]
# petals: ring -> count,length,final angle,half width,bud angle
rings=[(3,95,.16,1.35,.02),(3,125,.30,1.25,.06),(4,160,.52,1.05,.11),(5,200,.76,.90,.17),(5,245,1.02,.82,.23),(6,285,1.27,.72,.30),(7,305,1.50,.62,.38)]
petals=[];a=0;rnd=random.Random(4)
for k,(n,L,af,w,ab) in enumerate(rings):
    for j in range(n):
        petals.append((k,a+j*2*np.pi/n+rnd.uniform(-.1,.1),L*rnd.uniform(.95,1.05),af,w,ab))
    a+=2.4
NU,NV=16,18
u0=np.linspace(0,1,NU)[:,None]*np.ones((1,NV)); v=np.ones((NU,1))*np.linspace(-1,1,NV)[None,:]
u=u0*(1-.2*np.abs(v)**3-.035*np.exp(-(v/.18)**2))
TILT=.30
def rose(t):
    p=np.clip(t/7.0,0,1)
    polys=[]
    spin=-.55*(1-ss(t/8.0))
    zoom=0.80+0.16*ss(t/7.5)
    for k,phi,L,af,wd,ab in petals:
        o=ss((p-(6-k)*.07)/.55)
        al=ab+(af-ab)*o
        th=al*(.55+.75*u)+(.55*o*(k/6))*np.clip((u-.72)/.28,0,1)**2
        du=np.diff(u,axis=0,prepend=0)
        r=np.cumsum(np.sin(th)*du,axis=0)*L+6+k*2
        z=np.cumsum(np.cos(th)*du,axis=0)*L
        width=wd*(.5+.5*np.sin(np.minimum(u*1.5,1)*np.pi/2))
        ang=phi+spin+v*width
        rr=r*(1+.05*v*v*u)+v*5*u
        z2=z+14*v*v*u*o
        X=rr*np.cos(ang);Y=rr*np.sin(ang);Z=z2-k*7
        Y2=Y*np.cos(TILT)-Z*np.sin(TILT); Z2=Y*np.sin(TILT)+Z*np.cos(TILT)
        per=1+Z2/1600
        px=(W/2+X*per*zoom)*S; py=(H*.475+Y2*per*zoom)*S
        for i in range(NU-1):
            for b in range(NV-1):
                um=u0[i,b]; vm=(v[i,b]+v[i,b+1])/2
                base=np.array([62,3,24])+(np.array([214,24,70])-np.array([62,3,24]))*min(1,um*1.15)
                light=.82+.25*np.cos(phi+spin+vm*wd+2.3)-.12*abs(vm)**2
                col=base*light
                rim=max(0,(um-.83)/.17)**1.5
                col=col*(1-rim)+np.array([255,170,188])*rim*(.8+.2*light)
                pts=[(px[i,b],py[i,b]),(px[i,b+1],py[i,b+1]),(px[i+1,b+1],py[i+1,b+1]),(px[i+1,b],py[i+1,b])]
                polys.append((Z2[i:i+2,b:b+2].mean(),pts,tuple(int(c) for c in np.clip(col,0,255))))
    polys.sort(key=lambda q:q[0])
    im=Image.new('RGBA',(W*S,H*S),(0,0,0,0)); d=ImageDraw.Draw(im)
    for _,pts,c in polys: d.polygon(pts,fill=c+(255,),outline=c+(255,))
    return im.resize((W,H),Image.LANCZOS)
drift=[(rnd.uniform(0,W),rnd.uniform(0,H),rnd.uniform(25,60),rnd.uniform(8,17),rnd.uniform(0,6)) for _ in range(14)]

cf=ImageFont.truetype(F+'DejaVuSansMono.ttf',19)
src=inspect.getsource(rose).split('def rose(t):')[1].split('polys.sort')[0]
LINES=['def rose(t):']+[l[:52] for l in src.split('\n')[1:] if l.strip() not in ('','pass')]
TOK=re.compile(r"(\b(?:def|for|in|if|return|range)\b)|(\b\d*\.?\d+\b)|(\w+(?=\())|(#.*)|(\w+|\s+|.)")
COL=[(255,121,160),(255,184,108),(130,170,255),(110,120,140),(215,218,228)]
def window(im,t):
    x0,y0,x1,y1=28,925,692,1240; LH=28
    ov=Image.new('RGBA',(W,H),(0,0,0,0)); o=ImageDraw.Draw(ov)
    o.rounded_rectangle((x0,y0,x1,y1),18,fill=(27,28,36,238))
    im.paste(ov,(0,0),ov)
    body=Image.new('RGB',(x1-x0-16,y1-y0-64),(27,28,36)); b=ImageDraw.Draw(body)
    pos=t/(N/FPS)*(len(LINES)-10)*LH; first=int(pos//LH); hl=first+5
    for i in range(first,min(first+11,len(LINES))):
        y=i*LH-pos
        if i==hl: b.rectangle((0,y,body.width,y+LH),fill=(45,47,62))
        b.text((8,y+3),f'{i+1:>2}',font=cf,fill=(90,94,112))
        x=52
        for m in TOK.finditer(LINES[i]):
            b.text((x,y+3),m.group(),font=cf,fill=COL[m.lastindex-1]); x+=b.textlength(m.group(),font=cf)
    im.paste(body,(x0+8,y0+52))
    d=ImageDraw.Draw(im)
    for i,c in enumerate(((255,95,87),(254,188,46),(40,200,64))):
        d.ellipse((x0+20+i*26,y0+19,x0+34+i*26,y0+33),fill=c)
    d.text((x0+112,y0+26),'bloom.py — rose()',font=cf,fill=(150,154,170),anchor='lm')
def frame(t):
    im=BG.copy()
    r=rose(t); arr=np.array(r,np.float32)
    rimg=Image.fromarray(np.clip(arr[...,:3]*(.80+.34*tex),0,255).astype(np.uint8))
    mask=r.split()[3]
    glow=Image.new('RGB',(W,H),(0,0,0)); glow.paste(rimg,(0,0),mask)
    glow=glow.filter(ImageFilter.GaussianBlur(28))
    im=ImageChops.screen(im,glow.point(lambda q:int(q*.6)))
    im.paste(rimg,(0,0),mask)
    fl=Image.new('RGBA',(W,H),(0,0,0,0)); fd=ImageDraw.Draw(fl)
    fa=int(170*ss((t-3)/2))
    for x,y,sp,s,ph in drift:
        cx=x+30*np.sin(t+ph); cy=(y+sp*t)%H; q=t*1.3+ph
        pts=[(cx+s*np.cos(a)*np.cos(q)-s*.6*np.sin(a)*np.sin(q),cy+s*np.cos(a)*np.sin(q)+s*.6*np.sin(a)*np.cos(q)) for a in np.linspace(0,2*np.pi,16)]
        fd.polygon(pts,fill=(232,80,120,fa))
    fl=fl.filter(ImageFilter.GaussianBlur(3)); im.paste(fl,(0,0),fl)
    d=ImageDraw.Draw(im)
    s1,s2=TEXT1,TEXT2
    n=int(max(0,t-.5)*8)
    cur=int(t*2)%2==0
    for s,font,y,c,col in ((s1,f1,165,min(n,len(s1)),(232,215,222)),(s2,f2,255,max(0,min(n-len(s1)-3,len(s2))),(255,190,208))):
        x=(W-d.textlength(s,font=font))/2
        d.text((x,y),s[:c],font=font,fill=col,anchor='lm')
        active=(font is f1 and c<len(s1)) or (font is f2 and c>0)
        if active and (cur or c<len(s)):
            cx=x+d.textlength(s[:c],font=font)+5; d.line([(cx,y-26),(cx,y+26)],fill=col,width=3)
    window(im,t)
    return im
p=subprocess.Popen(['ffmpeg','-y','-loglevel','error','-f','rawvideo','-pix_fmt','rgb24','-s',f'{W}x{H}','-r',str(FPS),'-i','-','-c:v','libx264','-crf','19','-pix_fmt','yuv420p','-movflags','+faststart','rose.mp4'],stdin=subprocess.PIPE)
for i in range(N):
    p.stdin.write(frame(i/FPS).tobytes())
    if i%30==0: print(f'готово {i*100//N}%')
p.stdin.close(); p.wait()
print('Видео сохранено: rose.mp4')
try:
    from google.colab import files
    files.download('rose.mp4')
except ImportError:
    pass
