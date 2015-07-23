#!/usr/bin/python
# _*_ coding: utf-8 _*_
import sys
import	re

import time
from datetime import date,timedelta,datetime

reload(sys)
sys.setdefaultencoding('utf8')

# ㄱ ㄲ ㄴ ㄷ ㄸ ㄹ ㅁ ㅂ ㅃ ㅅ ㅆ ㅇ ㅈ ㅉ ㅊ ㅋ ㅌ ㅍ ㅎ # total : 19
CHO=[0x3131, 0x3132, 0x3134, 0x3137, 0x3138, 0x3139, 0x3141, 0x3142, 0x3143, 0x3145, 0x3146, 0x3147, 0x3148, 0x3149, 0x314a, 0x314b, 0x314c, 0x314d, 0x314e]

#ㅏㅐㅑㅒㅓㅔㅕㅖㅗㅘㅙㅚㅛㅜㅝㅞㅟㅠㅡㅢㅣ# total : 21
JUNG=[0x314f, 0x3150, 0x3151, 0x3152, 0x3153, 0x3154, 0x3155, 0x3156, 0x3157, 0x3158, 0x3159, 0x315a, 0x315b, 0x315c, 0x315d, 0x315e, 0x315f, 0x3160, 0x3161, 0x3162, 0x3163]

# ㄱㄲㄳㄴㄵㄶㄷㄹㄺㄻㄼㄽㄾㄿㅀㅁㅂㅄㅅㅆㅇㅈㅊㅋㅌㅍㅎ# total : 28
JONG=[0x0000, 0x3131, 0x3132, 0x3133, 0x3134, 0x3135, 0x3136, 0x3137, 0x3139, 0x313a, 0x313b, 0x313c, 0x313d, 0x313e, 0x313f, 0x3140, 0x3141, 0x3142, 0x3144, 0x3145, 0x3146, 0x3147, 0x3148, 0x314a, 0x314b, 0x314c, 0x314d, 0x314e]

ENG2KOR={"q":"ㅂ", "Q":"ㅃ", "w":"ㅈ", "W":"ㅉ", "e":"ㄷ", "E":"ㄸ", "r":"ㄱ", "R":"ㄲ", "t":"ㅅ", "T":"ㅆ", "y":"ㅛ", "u":"ㅕ", "i":"ㅑ", "o":"ㅐ", "O":"ㅒ", "p":"ㅔ", "P":"ㅖ", "a":"ㅁ", "s":"ㄴ", "d":"ㅇ", "f":"ㄹ", "g":"ㅎ", "h":"ㅗ", "j":"ㅓ", "k":"ㅏ", "l":"ㅣ", "z":"ㅋ", "x":"ㅌ", "c":"ㅊ", "v":"ㅍ", "b":"ㅠ", "n":"ㅜ", "m":"ㅡ"}

# ㄱ ㄲ ㄴ ㄷ ㄸ ㄹ ㅁ ㅂ ㅃ ㅅ ㅆ ㅇ ㅈ ㅉ ㅊ ㅋ ㅌ ㅍ ㅎ # total : 19
CHO_MAP={0x3131:0, 0x3132:1, 0x3134:2, 0x3137:3, 0x3138:4, 0x3139:5, 0x3141:6, 0x3142:7, 0x3143:8, 0x3145:9, 0x3146:10, 0x3147:11, 0x3148:12, 0x3149:13, 0x314a:14, 0x314b:15, 0x314c:16, 0x314d:17, 0x314e:18}

#ㅏㅐㅑㅒㅓㅔㅕㅖㅗㅘㅙㅚㅛㅜㅝㅞㅟㅠㅡㅢㅣ# total : 21
JUNG_MAP={0x314f:0, 0x3150:1, 0x3151:2, 0x3152:3, 0x3153:4, 0x3154:5, 0x3155:6, 0x3156:7, 0x3157:8, 0x3158:9, 0x3159:10, 0x315a:11, 0x315b:12, 0x315c:13, 0x315d:14, 0x315e:15, 0x315f:16, 0x3160:17, 0x3161:18, 0x3162:19, 0x3163:20}

# ㄱㄲㄳㄴㄵㄶㄷㄹㄺㄻㄼㄽㄾㄿㅀㅁㅂㅄㅅㅆㅇㅈㅊㅋㅌㅍㅎ# total : 28
JONG_MAP={0x0000:0, 0x3131:1, 0x3132:2, 0x3133:3, 0x3134:4, 0x3135:5, 0x3136:6, 0x3137:7, 0x3139:8, 0x313a:9, 0x313b:10, 0x313c:11, 0x313d:12, 0x313e:13, 0x313f:14, 0x3140:15, 0x3141:16, 0x3142:17, 0x3144:18, 0x3145:19, 0x3146:20, 0x3147:21, 0x3148:22, 0x314a:23, 0x314b:24, 0x314c:25, 0x314d:26, 0x314e:27}


ENG2CODE_SINGLE={"q":0x3142, "Q":0x3143, "w":0x3148, "W":0x3149, "e":0x3137, "E":0x3138, "r":0x3131, "R":0x3132, "t":0x3145, "T":0x3146, "y":0x315b, "u":0x3155, "i":0x3151, "o":0x3150, "O":0x3152, "p":0x3154, "P":0x3156, "a":0x3141, "s":0x3134, "d":0x3147, "f":0x3139, "g":0x314e, "h":0x3157, "j":0x3153, "k":0x314f, "l":0x3163, "z":0x314b, "x":0x314c, "c":0x314a, "v":0x314d, "b":0x3160, "n":0x315c, "m":0x3161}

ENG2CODE_DOUBLE={"rt":0x3133,"sw":0x3135,"sg":0x3136,"fr":0x313a,"fa":0x313b,"fq":0x313c,"ft":0x313d,"fx":0x313e,"fv":0x313f,"fg":0x3140,"qt":0x3144,"hk":0x3158,"ho":0x3159,"hl":0x315a,"nj":0x315d,"np":0x315e,"nl":0x315f,"ml":0x3162}

#ㄱㅅ, ㄴㅈ, ㄴㅎ, ㄹㄱ, ㄹㅁ, ㄹㅂ, ㄹㅅ, ㄹㅌ,ㄹㅍ  ㄹㅎ,  ㅂㅅ
JONG_DOUBLE={0x3133:(0x3131,0x3145), 0x3135:(0x3134,0x3148), 0x3136:(0x3134,0x314e), 0x313a:(0x3139,0x3131), 0x313b:(0x3139,0x3141), 0x313c:(0x3139,0x3142), 0x313d:(0x3139,0x3145), 0x313e:(0x3139,0x314c), 0x313f:(0x3139,0x314d), 0x3140:(0x3139,0x314e), 0x3144:(0x3142,0x3145) }


ALLOW_ALPHA=['0','1','2','3','4','5','6','7','8','9','-']

HAN_S=0xAC00
HAN_E=0xD7AF
DUMMY_IDX=1000
DUMMY_JONG=0

########################## hangul decomposition  library  #####################
def map2han(s):
	han_list=[]
	for ch in unicode(s):
		han=_alpha2han(ch)
		if han==None :
			return list(s) 
		else:
			han_list.append(han)
	return han_list
	
def _alpha2han(ch):
	if ch in ENG2KOR:
		return ENG2KOR[ch]
	elif ch in ALLOW_ALPHA:
		return ch
	else:
		return None

def digitcode(ch):
	ucode = ord(ch)
	return(ucode >=48 and ucode <=57)

def _asciicode(ucode):
	return(ucode >=32 and ucode <=126)

def _printable(ch):
	code = ord(ch)
	return(code >=32 and code <=126)

def allascii(s):
	for ch in unicode(s):
		if not _printable(ch):
			return False
	return True 

def startwithsymbol(s):
	return _asciisymbol(s[0])

def _asciisymbol(ch):
	code = ord(ch)
	if (code >=32 and code <=47):
		return True
	elif(code >=58 and code <=64):
		return True
	elif(code >=91 and code <=96):
		return True
	elif(code >=123 and code <=126):
		return True
	else:
		return False

def issyllable(ucode):
	return (ucode >=HAN_S and ucode<=HAN_E)

def validsyllable(ch):
	code=ord(ch)
	return (code >=HAN_S and code<=HAN_E)

def validjaso(ch):
	code = ord(ch)
	if code in CHO:
		return True
	elif code in JUNG:
		return True
	elif code in JONG and ch !=0:
		return True
	else:
		return False

def validquery(s):
	s=unicode(s)
	if(startwithsymbol(s)):
		return False
	else:
		for ch in s:
			if(not(_printable(ch)  or validsyllable(ch) or validjaso(ch))):
				return False
	return True

def getjasostr(s):
	jasolist = getjaso(s)
	jasostr=""
	firstjaso=""
	for idx,ucode in enumerate(jasolist):
		jasostr += str(unichr(ucode))
		if idx == 0:
			firstjaso=str(unichr(ucode))

	return (firstjaso,jasostr)

def getjasounistr(s):
	jasolist = getjaso(s)
	jasostr=""
	for idx,ucode in enumerate(jasolist):
		jasostr += unichr(ucode)
	return jasostr

def getjaso(s):
	jaso=[]
	try:
		unistr=unicode(s)
		for ucode in unistr:
			jaso += _split2jaso(ucode)
		return jaso
	except TypeError,e:
		return []


def _split2jaso(ucode):
	ucode_list=[]
	if validsyllable(ucode):
		#ch_list.append(unichr(_getcho(ucode)))
		ucode_list.append(_getcho(ucode))
		#ch_list.append(unichr(_getjung(ucode)))
		ucode_list.append(_getjung(ucode))
		jong = _getjong(ucode)
		if(jong is not None and jong != 0):
			#ch_list.append(unichr(jong))
			ucode_list.append(jong)
	else:
		ucode_list.append(ord(ucode))
	return ucode_list

def _getcho(ch):
	idx=_choidx(ch)
	if idx is not None:
		return CHO[idx]
	else:
		return ch 

def _choidx(ch):
	if validsyllable(ch):
		codeval = ord(ch)
		codeval -= HAN_S
		return (((codeval - (codeval % 28))/28)/21);
	else:
		return None 

def _getjung(ch):
	idx=_jungidx(ch)
	if idx is not None:
		return JUNG[idx]
	else:
		return ch 

def _jungidx(ch):
	if validsyllable(ch):
		codeval = ord(ch)
		codeval -= HAN_S
		return (((codeval - (codeval % 28))/28)%21);
	else:
		return None 

def _getjong(ch):
	idx=_jongidx(ch)
	if((idx is not None ) and (idx != 0)):
		return JONG[idx]
	else:
		return None 

def _jongidx(ch):
	if validsyllable(ch):
		codeval = ord(ch)
		codeval -= HAN_S
		return (codeval % 28)
	else:
		return None 

########################## edit distance #####################

def levenshteinDistance(s1,s2):
	if len(s1) > len(s2):
		s1,s2 = s2,s1
	distances = range(len(s1) + 1)
	for index2,char2 in enumerate(s2):
		newDistances = [index2+1]
		for index1,char1 in enumerate(s1):
			if char1 == char2:
				newDistances.append(distances[index1])
			else:
				newDistances.append(1 + min((distances[index1],distances[index1+1],newDistances[-1])))
		distances = newDistances
	return distances[-1]

########################## ek tranformation library  #####################
_CHO=1
_CHO_ONLY=10

_JONG=2
_JONG_ONLY=20

_JUNG=3
_OTHER=4

def jasotype(ucode):
	if isjong(ucode):
		if ischo(ucode):
			return _CHO
		else:
			return _JONG_ONLY
	elif ischo(ucode):
		if isjong(ucode):
			return _CHO
		else:
			return _CHO_ONLY

	elif isjung(ucode):
		return _JUNG 
	else:
		return _OTHER 

def ischo(ucode):
	return ucode in CHO_MAP

def isjung(ucode):
	return ucode in JUNG_MAP

def isjong(ucode):
	return ucode in JONG_MAP

def choidx(ucode):
	if ucode in CHO_MAP:
		return CHO_MAP[ucode]
	else:
		return None

def jungidx(ucode):
	if ucode in JUNG_MAP:
		return JUNG_MAP[ucode]
	else:
		return None

def jongidx(ucode):
	if ucode in JONG_MAP:
		return JONG_MAP[ucode]
	else:
		return None

def synthesizejaso(cho_idx,jung_idx,jong_idx=0):
	return (HAN_S + 28 * 21 * cho_idx + 28 * jung_idx + jong_idx)

def jasocodelist(chs):
	jaso=[]
	for ch in chs:
		if ch in ENG2CODE_SINGLE:
			jaso.append(ENG2CODE_SINGLE[ch])
		else:
			jaso.append(ord(ch))
	return jaso 

def str2date(datestr):
	try:
		(Y,m,d) = _parse_datestr(datestr)
		return datetime(Y,m,d).date()
	except:
		return None

def _parse_datestr(datestr):
	m=re.match(r'(\d{4})(\d{2})(\d{2})',str(datestr),re.M|re.I)
	return (int(m.group(1)),int(m.group(2)),int(m.group(3)))

def date_duration(date1,date2):
	return (date1-date2).days

def date2str(curdate):
	return curdate.strftime('%Y%m%d')

def dateforward(curdate,n):
	return (curdate + timedelta(n))
	

def main():
	while True:
		qry = raw_input("Enter a query : ")
		if qry.upper() == 'EXIT' :
			break;
		if allascii(qry) :
			print ''.join(map2han(qry))
		else:
			for ucode in getjaso(qry):
				print "syl:%s" %(unichr(ucode))

		

if __name__ == "__main__":
	main()
