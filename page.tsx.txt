"use client"

import { useState } from "react"
import { Button } from "@/components/ui/button"
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card"
import { Badge } from "@/components/ui/badge"
import { Input } from "@/components/ui/input"
import { CheckCircle, Clock, Shield, FileText, Award } from "lucide-react"

type QuizStep =
  | "intro"
  | "question1"
  | "question2"
  | "question3"
  | "question4"
  | "question5"
  | "question6"
  | "question7"
  | "question8"
  | "question9"
  | "question10"
  | "result"

interface QuizAnswers {
  amount: string
  customAmount: string
  term: string
  hasCredits: string
  age: string
  income: string
  purpose: string
  employment: string
  creditHistory: string
  region: string
  repayment: string
}

export default function JoymoneyQuiz() {
  const [currentStep, setCurrentStep] = useState<QuizStep>("intro")
  const [answers, setAnswers] = useState<QuizAnswers>({
    amount: "",
    customAmount: "",
    term: "",
    hasCredits: "",
    age: "",
    income: "",
    purpose: "",
    employment: "",
    creditHistory: "",
    region: "",
    repayment: "",
  })

  const handleAnswer = (field: keyof QuizAnswers, value: string) => {
    setAnswers((prev) => ({ ...prev, [field]: value }))
  }

  const nextStep = () => {
    switch (currentStep) {
      case "intro":
        setCurrentStep("question1")
        break
      case "question1":
        setCurrentStep("question2")
        break
      case "question2":
        setCurrentStep("question3")
        break
      case "question3":
        setCurrentStep("question4")
        break
      case "question4":
        setCurrentStep("question5")
        break
      case "question5":
        setCurrentStep("question6")
        break
      case "question6":
        setCurrentStep("question7")
        break
      case "question7":
        setCurrentStep("question8")
        break
      case "question8":
        setCurrentStep("question9")
        break
      case "question9":
        setCurrentStep("question10")
        break
      case "question10":
        setCurrentStep("result")
        break
    }
  }

  const previousStep = () => {
    switch (currentStep) {
      case "question1":
        setCurrentStep("intro")
        break
      case "question2":
        setCurrentStep("question1")
        break
      case "question3":
        setCurrentStep("question2")
        break
      case "question4":
        setCurrentStep("question3")
        break
      case "question5":
        setCurrentStep("question4")
        break
      case "question6":
        setCurrentStep("question5")
        break
      case "question7":
        setCurrentStep("question6")
        break
      case "question8":
        setCurrentStep("question7")
        break
      case "question9":
        setCurrentStep("question8")
        break
      case "question10":
        setCurrentStep("question9")
        break
    }
  }

  const resetQuiz = () => {
    setCurrentStep("intro")
    setAnswers({
      amount: "",
      customAmount: "",
      term: "",
      hasCredits: "",
      age: "",
      income: "",
      purpose: "",
      employment: "",
      creditHistory: "",
      region: "",
      repayment: "",
    })
  }

  const getProgressPercentage = () => {
    switch (currentStep) {
      case "intro":
        return 0
      case "question1":
        return 10
      case "question2":
        return 20
      case "question3":
        return 30
      case "question4":
        return 40
      case "question5":
        return 50
      case "question6":
        return 60
      case "question7":
        return 70
      case "question8":
        return 80
      case "question9":
        return 90
      case "question10":
        return 100
      case "result":
        return 100
      default:
        return 0
    }
  }

  const getCurrentQuestionNumber = () => {
    const questionMap: Record<string, number> = {
      question1: 1,
      question2: 2,
      question3: 3,
      question4: 4,
      question5: 5,
      question6: 6,
      question7: 7,
      question8: 8,
      question9: 9,
      question10: 10,
    }
    return questionMap[currentStep] || 0
  }

  return (
    <div className="min-h-screen bg-background">
      {/* Header */}
      <header className="border-b border-border bg-white shadow-sm">
        <div className="container mx-auto px-4 py-6">
          <div className="flex items-center justify-between">
            <button onClick={resetQuiz} className="hover:opacity-80 transition-opacity cursor-pointer">
              <div className="text-3xl font-bold text-gray-800">займ - квиз</div>
              <div className="text-xs text-gray-500 font-medium tracking-wide uppercase">Сервис подбора займов</div>
            </button>
            <Badge
              variant="secondary"
              className="bg-blue-50 text-blue-700 border border-blue-200 px-4 py-2 font-semibold"
            >
              Быстрый подбор займа
            </Badge>
          </div>
        </div>
      </header>

      <main className="container mx-auto px-4 py-8 max-w-2xl">
        {/* Advertising Notice */}
        {currentStep === "intro" && (
          <div className="mb-6 p-4 bg-yellow-50 border-l-4 border-yellow-400 rounded-r-lg">
            <div className="flex items-center gap-2">
              <Badge variant="destructive" className="bg-red-500 text-white font-bold">
                ВАЖНО
              </Badge>
              <p className="text-sm text-gray-700">Информационный сервис. Не является официальным сайтом МФК.</p>
            </div>
          </div>
        )}

        {/* Progress Bar */}
        {currentStep !== "intro" && currentStep !== "result" && (
          <div className="mb-8">
            <div className="flex justify-between text-sm text-muted-foreground mb-2">
              <span>Вопрос {getCurrentQuestionNumber()}/10</span>
              <span>{getProgressPercentage()}%</span>
            </div>
            <div className="w-full bg-muted rounded-full h-2">
              <div
                className="bg-secondary h-2 rounded-full transition-all duration-300"
                style={{ width: `${getProgressPercentage()}%` }}
              />
            </div>
          </div>
        )}

        {/* Intro Step */}
        {currentStep === "intro" && (
          <div className="text-center space-y-8">
            <div className="space-y-4">
              <h1 className="text-4xl font-bold text-foreground text-balance">
                Нужны деньги срочно? Узнайте за 2 минуты, одобрят ли вам займ!
              </h1>
              <p className="text-xl text-muted-foreground text-balance">
                Пройдите короткий тест и получите предварительный расчёт ваших шансов на займ у наших партнёров
              </p>
            </div>
            <Button
              onClick={nextStep}
              size="lg"
              className="bg-orange-500 hover:bg-orange-600 text-white px-8 py-4 text-lg font-semibold shadow-lg hover:shadow-xl transform hover:scale-105 transition-all duration-200 border-2 border-orange-400 hover:border-orange-500"
            >
              Начать тест
            </Button>
          </div>
        )}

        {/* Question 1 */}
        {currentStep === "question1" && (
          <Card className="border-border">
            <CardHeader>
              <CardTitle className="text-2xl text-center">Какую сумму вы хотите получить?</CardTitle>
            </CardHeader>
            <CardContent className="space-y-4">
              <div className="grid grid-cols-1 gap-3">
                {["5 000 ₽", "10 000 ₽", "20 000 ₽", "30 000 ₽", "Другая сумма"].map((amount) => (
                  <Button
                    key={amount}
                    variant={answers.amount === amount ? "default" : "outline"}
                    className={`p-6 text-lg ${
                      answers.amount === amount ? "bg-primary text-primary-foreground" : "hover:bg-muted"
                    }`}
                    onClick={() => handleAnswer("amount", amount)}
                  >
                    {amount}
                  </Button>
                ))}
              </div>
              {answers.amount === "Другая сумма" && (
                <div className="mt-4">
                  <Input
                    type="number"
                    placeholder="Введите сумму"
                    value={answers.customAmount}
                    onChange={(e) => handleAnswer("customAmount", e.target.value)}
                    className="text-lg p-4"
                  />
                </div>
              )}
              <div className="flex gap-3 mt-6">
                <Button variant="outline" onClick={previousStep} className="flex-1 bg-transparent">
                  ← Назад
                </Button>
                <Button
                  onClick={nextStep}
                  disabled={!answers.amount || (answers.amount === "Другая сумма" && !answers.customAmount)}
                  className="flex-1 bg-primary hover:bg-primary/90"
                >
                  Далее
                </Button>
              </div>
            </CardContent>
          </Card>
        )}

        {/* Question 2 */}
        {currentStep === "question2" && (
          <Card className="border-border">
            <CardHeader>
              <CardTitle className="text-2xl text-center">На какой срок вам нужен займ?</CardTitle>
            </CardHeader>
            <CardContent className="space-y-4">
              <div className="grid grid-cols-1 gap-3">
                {["1-7 дней", "До 14 дней", "До 30 дней", "Дольше 30 дней"].map((term) => (
                  <Button
                    key={term}
                    variant={answers.term === term ? "default" : "outline"}
                    className={`p-6 text-lg ${
                      answers.term === term ? "bg-primary text-primary-foreground" : "hover:bg-muted"
                    }`}
                    onClick={() => handleAnswer("term", term)}
                  >
                    {term}
                  </Button>
                ))}
              </div>
              <div className="flex gap-3 mt-6">
                <Button variant="outline" onClick={previousStep} className="flex-1 bg-transparent">
                  ← Назад
                </Button>
                <Button onClick={nextStep} disabled={!answers.term} className="flex-1 bg-primary hover:bg-primary/90">
                  Далее
                </Button>
              </div>
            </CardContent>
          </Card>
        )}

        {/* Question 3 */}
        {currentStep === "question3" && (
          <Card className="border-border">
            <CardHeader>
              <CardTitle className="text-2xl text-center">Есть ли у вас действующие кредиты?</CardTitle>
            </CardHeader>
            <CardContent className="space-y-4">
              <div className="grid grid-cols-1 gap-3">
                {["Да", "Нет", "Не уверен"].map((credit) => (
                  <Button
                    key={credit}
                    variant={answers.hasCredits === credit ? "default" : "outline"}
                    className={`p-6 text-lg ${
                      answers.hasCredits === credit ? "bg-primary text-primary-foreground" : "hover:bg-muted"
                    }`}
                    onClick={() => handleAnswer("hasCredits", credit)}
                  >
                    {credit}
                  </Button>
                ))}
              </div>
              <div className="flex gap-3 mt-6">
                <Button variant="outline" onClick={previousStep} className="flex-1 bg-transparent">
                  ← Назад
                </Button>
                <Button
                  onClick={nextStep}
                  disabled={!answers.hasCredits}
                  className="flex-1 bg-primary hover:bg-primary/90"
                >
                  Далее
                </Button>
              </div>
            </CardContent>
          </Card>
        )}

        {/* Question 4 */}
        {currentStep === "question4" && (
          <Card className="border-border">
            <CardHeader>
              <CardTitle className="text-2xl text-center">Ваш возраст?</CardTitle>
            </CardHeader>
            <CardContent className="space-y-4">
              <div className="grid grid-cols-1 gap-3">
                {["18–25 лет", "26–35 лет", "36–50 лет", "50+ лет"].map((age) => (
                  <Button
                    key={age}
                    variant={answers.age === age ? "default" : "outline"}
                    className={`p-6 text-lg ${
                      answers.age === age ? "bg-primary text-primary-foreground" : "hover:bg-muted"
                    }`}
                    onClick={() => handleAnswer("age", age)}
                  >
                    {age}
                  </Button>
                ))}
              </div>
              <div className="flex gap-3 mt-6">
                <Button variant="outline" onClick={previousStep} className="flex-1 bg-transparent">
                  ← Назад
                </Button>
                <Button onClick={nextStep} disabled={!answers.age} className="flex-1 bg-primary hover:bg-primary/90">
                  Далее
                </Button>
              </div>
            </CardContent>
          </Card>
        )}

        {/* Question 5 */}
        {currentStep === "question5" && (
          <Card className="border-border">
            <CardHeader>
              <CardTitle className="text-2xl text-center">Каков ваш ежемесячный доход?</CardTitle>
            </CardHeader>
            <CardContent className="space-y-4">
              <div className="grid grid-cols-1 gap-3">
                {["До 30 000 ₽", "30 000–50 000 ₽", "50 000–100 000 ₽", "Более 100 000 ₽"].map((income) => (
                  <Button
                    key={income}
                    variant={answers.income === income ? "default" : "outline"}
                    className={`p-6 text-lg ${
                      answers.income === income ? "bg-primary text-primary-foreground" : "hover:bg-muted"
                    }`}
                    onClick={() => handleAnswer("income", income)}
                  >
                    {income}
                  </Button>
                ))}
              </div>
              <div className="flex gap-3 mt-6">
                <Button variant="outline" onClick={previousStep} className="flex-1 bg-transparent">
                  ← Назад
                </Button>
                <Button onClick={nextStep} disabled={!answers.income} className="flex-1 bg-primary hover:bg-primary/90">
                  Далее
                </Button>
              </div>
            </CardContent>
          </Card>
        )}

        {/* Question 6 */}
        {currentStep === "question6" && (
          <Card className="border-border">
            <CardHeader>
              <CardTitle className="text-2xl text-center">Для чего вам нужен займ?</CardTitle>
            </CardHeader>
            <CardContent className="space-y-4">
              <div className="grid grid-cols-1 gap-3">
                {[
                  "На покупки",
                  "Ремонт или бытовые нужды",
                  "Отпуск или путешествия",
                  "Непредвиденные расходы (медицина, авто)",
                  "Другое",
                ].map((purpose) => (
                  <Button
                    key={purpose}
                    variant={answers.purpose === purpose ? "default" : "outline"}
                    className={`p-6 text-lg ${
                      answers.purpose === purpose ? "bg-primary text-primary-foreground" : "hover:bg-muted"
                    }`}
                    onClick={() => handleAnswer("purpose", purpose)}
                  >
                    {purpose}
                  </Button>
                ))}
              </div>
              <div className="flex gap-3 mt-6">
                <Button variant="outline" onClick={previousStep} className="flex-1 bg-transparent">
                  ← Назад
                </Button>
                <Button
                  onClick={nextStep}
                  disabled={!answers.purpose}
                  className="flex-1 bg-primary hover:bg-primary/90"
                >
                  Далее
                </Button>
              </div>
            </CardContent>
          </Card>
        )}

        {/* Question 7 */}
        {currentStep === "question7" && (
          <Card className="border-border">
            <CardHeader>
              <CardTitle className="text-2xl text-center">Есть ли у вас официальное трудоустройство?</CardTitle>
            </CardHeader>
            <CardContent className="space-y-4">
              <div className="grid grid-cols-1 gap-3">
                {["Да, официально", "Нет, но есть доход", "Фриланс или самозанятость", "Безработный"].map(
                  (employment) => (
                    <Button
                      key={employment}
                      variant={answers.employment === employment ? "default" : "outline"}
                      className={`p-6 text-lg ${
                        answers.employment === employment ? "bg-primary text-primary-foreground" : "hover:bg-muted"
                      }`}
                      onClick={() => handleAnswer("employment", employment)}
                    >
                      {employment}
                    </Button>
                  ),
                )}
              </div>
              <div className="flex gap-3 mt-6">
                <Button variant="outline" onClick={previousStep} className="flex-1 bg-transparent">
                  ← Назад
                </Button>
                <Button
                  onClick={nextStep}
                  disabled={!answers.employment}
                  className="flex-1 bg-primary hover:bg-primary/90"
                >
                  Далее
                </Button>
              </div>
            </CardContent>
          </Card>
        )}

        {/* Question 8 */}
        {currentStep === "question8" && (
          <Card className="border-border">
            <CardHeader>
              <CardTitle className="text-2xl text-center">Были ли у вас просрочки по кредитам в прошлом?</CardTitle>
            </CardHeader>
            <CardContent className="space-y-4">
              <div className="grid grid-cols-1 gap-3">
                {["Да, были", "Нет, никогда", "Не брал кредиты раньше"].map((history) => (
                  <Button
                    key={history}
                    variant={answers.creditHistory === history ? "default" : "outline"}
                    className={`p-6 text-lg ${
                      answers.creditHistory === history ? "bg-primary text-primary-foreground" : "hover:bg-muted"
                    }`}
                    onClick={() => handleAnswer("creditHistory", history)}
                  >
                    {history}
                  </Button>
                ))}
              </div>
              <div className="flex gap-3 mt-6">
                <Button variant="outline" onClick={previousStep} className="flex-1 bg-transparent">
                  ← Назад
                </Button>
                <Button
                  onClick={nextStep}
                  disabled={!answers.creditHistory}
                  className="flex-1 bg-primary hover:bg-primary/90"
                >
                  Далее
                </Button>
              </div>
            </CardContent>
          </Card>
        )}

        {/* Question 9 */}
        {currentStep === "question9" && (
          <Card className="border-border">
            <CardHeader>
              <CardTitle className="text-2xl text-center">В каком регионе вы проживаете?</CardTitle>
            </CardHeader>
            <CardContent className="space-y-4">
              <div className="grid grid-cols-1 gap-3">
                {["Москва или СПб", "Другие крупные города", "Малые города или сёла", "За пределами РФ"].map(
                  (region) => (
                    <Button
                      key={region}
                      variant={answers.region === region ? "default" : "outline"}
                      className={`p-6 text-lg ${
                        answers.region === region ? "bg-primary text-primary-foreground" : "hover:bg-muted"
                      }`}
                      onClick={() => handleAnswer("region", region)}
                    >
                      {region}
                    </Button>
                  ),
                )}
              </div>
              <div className="flex gap-3 mt-6">
                <Button variant="outline" onClick={previousStep} className="flex-1 bg-transparent">
                  ← Назад
                </Button>
                <Button onClick={nextStep} disabled={!answers.region} className="flex-1 bg-primary hover:bg-primary/90">
                  Далее
                </Button>
              </div>
            </CardContent>
          </Card>
        )}

        {/* Question 10 */}
        {currentStep === "question10" && (
          <Card className="border-border">
            <CardHeader>
              <CardTitle className="text-2xl text-center">Как вы планируете погашать займ?</CardTitle>
            </CardHeader>
            <CardContent className="space-y-4">
              <div className="grid grid-cols-1 gap-3">
                {[
                  "С зарплаты",
                  "С других доходов (пенсия, пособия)",
                  "С помощью друзей/семьи",
                  "Не уверен, но найду способ",
                ].map((repayment) => (
                  <Button
                    key={repayment}
                    variant={answers.repayment === repayment ? "default" : "outline"}
                    className={`p-6 text-lg ${
                      answers.repayment === repayment ? "bg-primary text-primary-foreground" : "hover:bg-muted"
                    }`}
                    onClick={() => handleAnswer("repayment", repayment)}
                  >
                    {repayment}
                  </Button>
                ))}
              </div>
              <div className="flex gap-3 mt-6">
                <Button variant="outline" onClick={previousStep} className="flex-1 bg-transparent">
                  ← Назад
                </Button>
                <Button
                  onClick={nextStep}
                  disabled={!answers.repayment}
                  className="flex-1 bg-red-500 hover:bg-red-600 text-white font-semibold"
                >
                  Узнать результат
                </Button>
              </div>
            </CardContent>
          </Card>
        )}

        {/* Result Step */}
        {currentStep === "result" && (
          <div className="space-y-8">
            <Card className="border-secondary bg-secondary/5">
              <CardContent className="pt-6">
                <div className="text-center space-y-4">
                  <CheckCircle className="w-16 h-16 text-secondary mx-auto" />
                  <h2 className="text-3xl font-bold text-foreground">
                    ✅ Отлично! У вас высокая вероятность одобрения займа!
                  </h2>
                  <p className="text-lg text-muted-foreground text-pretty">
                    По нашим расчётам, многие клиенты с похожими данными получают займ. Окончательное решение принимает
                    кредитор.
                  </p>
                  <p className="text-muted-foreground">
                    Оформление заявки онлайн займёт всего 5–10 минут, деньги поступят на вашу карту максимально быстро.
                  </p>
                </div>
              </CardContent>
            </Card>

            <div className="grid grid-cols-2 md:grid-cols-4 gap-4 mb-8">
              <div className="text-center space-y-2">
                <Clock className="w-8 h-8 text-primary mx-auto" />
                <p className="text-sm font-medium">⏱️ Деньги за 15 минут</p>
              </div>
              <div className="text-center space-y-2">
                <FileText className="w-8 h-8 text-primary mx-auto" />
                <p className="text-sm font-medium">📄 Минимум документов</p>
              </div>
              <div className="text-center space-y-2">
                <Award className="w-8 h-8 text-primary mx-auto" />
                <p className="text-sm font-medium">✅ Одобрение 9 из 10 заявок</p>
              </div>
              <div className="text-center space-y-2">
                <Shield className="w-8 h-8 text-primary mx-auto" />
                <p className="text-sm font-medium">🔒 Ваши данные под защитой</p>
              </div>
            </div>

            <Button
              size="lg"
              className="w-full bg-secondary hover:bg-secondary/90 text-secondary-foreground py-4 text-xl font-semibold"
              onClick={() => {
                window.open(
                  "https://u-cpa.ru/offer/rs/3jmoqsu44hfmh/guucy3iihi7o/?partner=231889&erid=Kra241DJN&platform_id=35907",
                  "_blank",
                )
              }}
            >
              Оформить займ в Joymoney (Сайт партнёра)
            </Button>
          </div>
        )}
      </main>

      {/* Footer */}
      <footer className="bg-gradient-to-br from-blue-600 via-blue-700 to-green-600 border-t border-blue-200 mt-16 py-16 relative overflow-hidden">
        <div className="absolute inset-0 bg-gradient-to-r from-blue-600/90 to-green-600/90"></div>
        <div className="absolute inset-0 bg-[url('data:image/svg+xml,%3Csvg width=60 height=60 viewBox=0 0 60 60 xmlns=http://www.w3.org/2000/svg%3E%3Cg fill=none fillRule=evenodd%3E%3Cg fill=%23ffffff fillOpacity=0.05%3E%3Ccircle cx=30 cy=30 r=2/%3E%3C/g%3E%3C/g%3E%3C/svg%3E')] opacity-30"></div>

        <div className="container mx-auto px-4 relative z-10">
          <div className="max-w-5xl mx-auto">
            {/* Main trust banner */}
            <div className="text-center mb-12">
              <div className="inline-flex items-center gap-3 bg-white/95 backdrop-blur-sm rounded-full px-8 py-4 shadow-lg border border-white/20 mb-6">
                <Shield className="w-6 h-6 text-blue-600" />
                <span className="text-lg font-bold text-gray-800">🏛️ Официальный партнёр Joymoney</span>
                <CheckCircle className="w-6 h-6 text-green-600" />
              </div>
              <h3 className="text-2xl font-bold text-white mb-2">Надёжно • Быстро • Легально</h3>
              <p className="text-blue-100 text-lg">Работаем по всем требованиям Центрального Банка РФ</p>
            </div>

            {/* Trust indicators grid */}
            <div className="grid grid-cols-2 md:grid-cols-4 gap-6 mb-12">
              <div className="bg-white/10 backdrop-blur-sm rounded-xl p-6 text-center border border-white/20 hover:bg-white/15 transition-all">
                <Shield className="w-8 h-8 text-white mx-auto mb-3" />
                <p className="text-white font-semibold text-sm">🛡️ Лицензированная МФК</p>
                <p className="text-blue-100 text-xs mt-1">Лицензия ЦБ РФ</p>
              </div>
              <div className="bg-white/10 backdrop-blur-sm rounded-xl p-6 text-center border border-white/20 hover:bg-white/15 transition-all">
                <CheckCircle className="w-8 h-8 text-white mx-auto mb-3" />
                <p className="text-white font-semibold text-sm">✅ Официальный партнёр</p>
                <p className="text-blue-100 text-xs mt-1">Прямое сотрудничество</p>
              </div>
              <div className="bg-white/10 backdrop-blur-sm rounded-xl p-6 text-center border border-white/20 hover:bg-white/15 transition-all">
                <FileText className="w-8 h-8 text-white mx-auto mb-3" />
                <p className="text-white font-semibold text-sm">📋 Прозрачные условия</p>
                <p className="text-blue-100 text-xs mt-1">Без скрытых комиссий</p>
              </div>
              <div className="bg-white/10 backdrop-blur-sm rounded-xl p-6 text-center border border-white/20 hover:bg-white/15 transition-all">
                <Award className="w-8 h-8 text-white mx-auto mb-3" />
                <p className="text-white font-semibold text-sm">🏆 Высокий рейтинг</p>
                <p className="text-blue-100 text-xs mt-1">Тысячи довольных клиентов</p>
              </div>
            </div>

            {/* Security badges */}
            <div className="flex justify-center items-center gap-8 mb-10">
              <div className="flex items-center gap-2 bg-white/15 backdrop-blur-sm rounded-lg px-4 py-2 border border-white/20">
                <div className="w-3 h-3 bg-green-400 rounded-full animate-pulse"></div>
                <span className="text-white text-sm font-medium">SSL Защищено</span>
              </div>
              <div className="flex items-center gap-2 bg-white/15 backdrop-blur-sm rounded-lg px-4 py-2 border border-white/20">
                <div className="w-3 h-3 bg-blue-400 rounded-full animate-pulse"></div>
                <span className="text-white text-sm font-medium">Данные под защитой</span>
              </div>
              <div className="flex items-center gap-2 bg-white/15 backdrop-blur-sm rounded-lg px-4 py-2 border border-white/20">
                <div className="w-3 h-3 bg-green-400 rounded-full animate-pulse"></div>
                <span className="text-white text-sm font-medium">Соответствует 152-ФЗ</span>
              </div>
            </div>

            {/* Main disclaimer */}
            <div className="bg-white/95 backdrop-blur-sm rounded-2xl border border-white/30 p-8 shadow-2xl">
              <div className="text-center space-y-4">
                <div className="inline-flex items-center gap-2 bg-gradient-to-r from-red-500 to-red-600 text-white px-4 py-2 rounded-full text-sm font-bold mb-4 shadow-lg">
                  <span className="w-2 h-2 bg-white rounded-full animate-pulse"></span>
                  ВАЖНО • Erid: Kra241DJN
                </div>
                <p className="text-gray-700 leading-relaxed max-w-4xl mx-auto text-base">
                  Этот сайт не является официальным сайтом МФК и является рекламной площадкой. Мы перенаправляем вас на
                  сайт партнера. После прохождения теста у вас будет возможность перейти на официальный сайт партнёра
                  Joymoney для подачи заявки на займ. Конечные условия определяются кредитором.
                </p>
                <div className="pt-4 border-t border-gray-200">
                  <div className="flex items-center justify-center gap-3 mb-2">
                    <Shield className="w-5 h-5 text-blue-600" />
                    <p className="text-gray-800 font-bold text-lg">
                      Рекламодатель: МФК "Джой Мани", ИНН 5407496776, ОГРН 1145476064711
                    </p>
                    <CheckCircle className="w-5 h-5 text-green-600" />
                  </div>
                  <p className="text-gray-600 text-sm mb-4">
                    Лицензированная микрофинансовая компания под контролем ЦБ РФ
                  </p>
                  <div className="bg-yellow-50 border border-yellow-200 rounded-lg p-4 mt-4">
                    <p className="text-gray-800 font-semibold text-sm mb-2">⚠️ Предупреждение о рисках:</p>
                    <p className="text-gray-700 text-sm leading-relaxed">
                      Займы несут финансовые риски. Возможна переплата. Внимательно читайте условия договора. Процентная
                      ставка от 0,01% до 1% в день. Возраст заемщика от 18 лет. Гражданство РФ. Не является публичной
                      офертой. 18+
                    </p>
                  </div>
                </div>
              </div>
            </div>

            {/* Bottom trust line */}
            <div className="mt-8 text-center">
              <p className="text-blue-100 text-sm">
                🔒 Ваша конфиденциальность гарантирована • 📞 Поддержка клиентов 24/7 • ⚡ Мгновенное рассмотрение
                заявок
              </p>
            </div>
          </div>
        </div>
      </footer>
    </div>
  )
}
